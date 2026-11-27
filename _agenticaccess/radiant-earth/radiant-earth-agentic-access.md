---
acting_count: 23
action_class_counts:
  acting: 23
  connected: 16
api_specs:
- filename: radiant-earth-accounts-api-openapi.yml
  format: yaml
  label: Radiant Earth Accounts API
  slug: radiant-earth-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radiant-earth/openapi/radiant-earth-accounts-api-openapi.yml
- filename: radiant-earth-api-keys-api-openapi.yml
  format: yaml
  label: Radiant Earth API Keys API
  slug: radiant-earth-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radiant-earth/openapi/radiant-earth-api-keys-api-openapi.yml
- filename: radiant-earth-authentication-api-openapi.yml
  format: yaml
  label: Radiant Earth Authentication API
  slug: radiant-earth-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radiant-earth/openapi/radiant-earth-authentication-api-openapi.yml
- filename: radiant-earth-data-connections-api-openapi.yml
  format: yaml
  label: Radiant Earth Data Connections API
  slug: radiant-earth-data-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radiant-earth/openapi/radiant-earth-data-connections-api-openapi.yml
- filename: radiant-earth-memberships-api-openapi.yml
  format: yaml
  label: Radiant Earth Memberships API
  slug: radiant-earth-memberships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radiant-earth/openapi/radiant-earth-memberships-api-openapi.yml
- filename: radiant-earth-repositories-api-openapi.yml
  format: yaml
  label: Radiant Earth Repositories API
  slug: radiant-earth-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radiant-earth/openapi/radiant-earth-repositories-api-openapi.yml
consequence_counts:
  read: 16
  safety-critical: 5
  write: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 5
kind: agentic-access
layout: agentic-access
method: generated
name: Radiant Earth Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /accounts/{account_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api-keys/{access_key_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /data-connections/{data_connection_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /memberships/{membership_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /repositories/{account_id}/{repository_id}
operation_count: 39
overview: 'Radiant Earth exposes 39 API operations that an AI agent could call, of which 23 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read, 18 write, and 5 safety-critical.


  5 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Radiant Earth
provider_slug: radiant-earth
slug: radiant-earth-agentic-access
source_filename: radiant-earth-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/radiant-earth-accounts-api-openapi.yml, openapi/radiant-earth-api-keys-api-openapi.yml,\n  openapi/radiant-earth-authentication-api-openapi.yml, openapi/radiant-earth-data-connections-api-openapi.yml,\n  openapi/radiant-earth-memberships-api-openapi.yml, openapi/radiant-earth-repositories-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 39\n  by_action_class:\n    acting: 23\n    connected: 16\n  by_consequence:\n    write: 18\n    read: 16\n    safety-critical: 5\n  human_in_the_loop_required: 5\noperations:\n- path: /accounts/{account_id}/api-keys\n  method: post\n  operationId: postAccountsByAccountIdApiKeys\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{account_id}/api-keys\n  method: get\n  operationId: getAccountsByAccountIdApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{account_id}/flags\n  method: get\n  operationId: getAccountsByAccountIdFlags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{account_id}/flags\n  method: put\n  operationId: putAccountsByAccountIdFlags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{account_id}\n  method: get\n  operationId: getAccountsByAccountId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{account_id}\n  method: delete\n  operationId: deleteAccountsByAccountId\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /accounts/{account_id}/members\n  method: post\n  operationId: postAccountsByAccountIdMembers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{account_id}/members\n  method: get\n  operationId: getAccountsByAccountIdMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{account_id}/profile\n  method: get\n  operationId: getAccountsByAccountIdProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{account_id}/profile\n  method: put\n  operationId: putAccountsByAccountIdProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts\n  method: post\n \
  \ operationId: postAccounts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{account_id}/api-keys\n  method: post\n  operationId: postAccountsByAccountIdApiKeys\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{account_id}/api-keys\n  method: get\n  operationId: getAccountsByAccountIdApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-keys/{access_key_id}\n  method: delete\n  operationId:\
  \ deleteApiKeysByAccessKeyId\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /repositories/{account_id}/{repository_id}/api-keys\n  method: post\n  operationId: postRepositoriesByAccountIdByRepositoryIdApiKeys\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repositories/{account_id}/{repository_id}/api-keys\n  method: get\n  operationId: getRepositoriesByAccountIdByRepositoryIdApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /whoami\n  method: get\n  operationId: getWhoami\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-connections/{data_connection_id}\n  method: get\n  operationId: getDataConnectionsByDataConnectionId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-connections/{data_connection_id}\n  method: put\n  operationId: putDataConnectionsByDataConnectionId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data-connections/{data_connection_id}\n  method: delete\n  operationId: deleteDataConnectionsByDataConnectionId\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /data-connections/available\n  method: get\n  operationId: getDataConnectionsAvailable\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-connections\n  method: get\n  operationId: getDataConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-connections\n  method: post\n  operationId: postDataConnections\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{account_id}/members\n  method: post\n  operationId: postAccountsByAccountIdMembers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{account_id}/members\n  method: get\n  operationId: getAccountsByAccountIdMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /memberships/{membership_id}/accept\n  method: post\n  operationId: postMembershipsByMembershipIdAccept\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /memberships/{membership_id}/reject\n  method: post\n  operationId: postMembershipsByMembershipIdReject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /memberships/{membership_id}/revoke\n  method: post\n  operationId: postMembershipsByMembershipIdRevoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /memberships/{membership_id}/update-role\n\
  \  method: post\n  operationId: postMembershipsByMembershipIdUpdateRole\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repositories/{account_id}/{repository_id}/members\n  method: post\n  operationId: postRepositoriesByAccountIdByRepositoryIdMembers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repositories/{account_id}/{repository_id}/members\n  method: get\n  operationId: getRepositoriesByAccountIdByRepositoryIdMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /repositories/{account_id}/{repository_id}/api-keys\n  method: post\n  operationId: postRepositoriesByAccountIdByRepositoryIdApiKeys\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repositories/{account_id}/{repository_id}/api-keys\n  method: get\n  operationId: getRepositoriesByAccountIdByRepositoryIdApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repositories/{account_id}/{repository_id}\n  method: put\n  operationId: putRepositoriesByAccountIdByRepositoryId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repositories/{account_id}/{repository_id}\n  method: delete\n  operationId: deleteRepositoriesByAccountIdByRepositoryId\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /repositories/{account_id}/{repository_id}\n  method: get\n  operationId: getRepositoriesByAccountIdByRepositoryId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repositories/{account_id}/{repository_id}/members\n  method: post\n  operationId: postRepositoriesByAccountIdByRepositoryIdMembers\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repositories/{account_id}/{repository_id}/members\n  method: get\n  operationId: getRepositoriesByAccountIdByRepositoryIdMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repositories/{account_id}\n  method: post\n  operationId: postRepositoriesByAccountId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/radiant-earth/agentic-access/radiant-earth-agentic-access.yml
summary_line: 39 operations · 23 acting · 5 human-in-the-loop
tags:
- Company
- Non-Profit
- Open Data
- Geospatial
- Earth Observation
- Cloud-Native Geospatial
- STAC
- Data Publishing
---
