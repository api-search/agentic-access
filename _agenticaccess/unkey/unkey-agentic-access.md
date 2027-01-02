---
acting_count: 28
action_class_counts:
  acting: 28
  connected: 14
api_specs:
- filename: unkey-analytics-api-openapi.yml
  format: yaml
  label: Unkey Analytics API
  slug: unkey-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-analytics-api-openapi.yml
- filename: unkey-deploy-api-openapi.yml
  format: yaml
  label: Unkey Deploy API
  slug: unkey-deploy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-deploy-api-openapi.yml
- filename: unkey-identities-api-openapi.yml
  format: yaml
  label: Unkey Identities API
  slug: unkey-identities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-identities-api-openapi.yml
- filename: unkey-keys-api-openapi.yml
  format: yaml
  label: Unkey Keys API
  slug: unkey-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-keys-api-openapi.yml
- filename: unkey-liveness-api-openapi.yml
  format: yaml
  label: Unkey Liveness API
  slug: unkey-liveness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-liveness-api-openapi.yml
- filename: unkey-permissions-api-openapi.yml
  format: yaml
  label: Unkey Permissions API
  slug: unkey-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-permissions-api-openapi.yml
- filename: unkey-apis-api-openapi.yml
  format: yaml
  label: Unkey APIS API
  slug: unkey-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-apis-api-openapi.yml
- filename: unkey-apps-api-openapi.yml
  format: yaml
  label: Unkey Apps API
  slug: unkey-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-apps-api-openapi.yml
- filename: unkey-cli-api-openapi.yml
  format: yaml
  label: Unkey Cli API
  slug: unkey-cli-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-cli-api-openapi.yml
- filename: unkey-connections-api-openapi.yml
  format: yaml
  label: Unkey Connections API
  slug: unkey-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-connections-api-openapi.yml
- filename: unkey-databases-api-openapi.yml
  format: yaml
  label: Unkey Databases API
  slug: unkey-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-databases-api-openapi.yml
- filename: unkey-deployments-api-openapi.yml
  format: yaml
  label: Unkey Deployments API
  slug: unkey-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-deployments-api-openapi.yml
- filename: unkey-domains-api-openapi.yml
  format: yaml
  label: Unkey Domains API
  slug: unkey-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-domains-api-openapi.yml
- filename: unkey-environments-api-openapi.yml
  format: yaml
  label: Unkey Environments API
  slug: unkey-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-environments-api-openapi.yml
- filename: unkey-gateway-api-openapi.yml
  format: yaml
  label: Unkey Gateway API
  slug: unkey-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-gateway-api-openapi.yml
- filename: unkey-github-api-openapi.yml
  format: yaml
  label: Unkey GitHub API
  slug: unkey-github-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-github-api-openapi.yml
- filename: unkey-integrations-api-openapi.yml
  format: yaml
  label: Unkey Integrations API
  slug: unkey-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-integrations-api-openapi.yml
- filename: unkey-logs-api-openapi.yml
  format: yaml
  label: Unkey Logs API
  slug: unkey-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-logs-api-openapi.yml
- filename: unkey-portal-api-openapi.yml
  format: yaml
  label: Unkey Portal API
  slug: unkey-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-portal-api-openapi.yml
- filename: unkey-projects-api-openapi.yml
  format: yaml
  label: Unkey Projects API
  slug: unkey-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-projects-api-openapi.yml
- filename: unkey-rootkeys-api-openapi.yml
  format: yaml
  label: Unkey Root Keys API
  slug: unkey-rootkeys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-rootkeys-api-openapi.yml
- filename: unkey-workspace-api-openapi.yml
  format: yaml
  label: Unkey Workspace API
  slug: unkey-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-workspace-api-openapi.yml
- filename: unkey-rate-limit-api-openapi.yml
  format: yaml
  label: Unkey Rate Limit API
  slug: unkey-rate-limit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-rate-limit-api-openapi.yml
consequence_counts:
  physical: 1
  read: 14
  safety-critical: 3
  write: 24
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: Unkey Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v2/ratelimit.deleteOverride
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v2/ratelimit.getOverride
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v2/ratelimit.setOverride
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/deploy.createDeployment
operation_count: 42
overview: 'Unkey exposes 42 API operations that an AI agent could call, of which 28 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read, 24 write, 1 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Unkey
provider_slug: unkey
slug: unkey-agentic-access
source_filename: unkey-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-09-23'\nmethod: generated\nsource: openapi/unkey-analytics-api-openapi.yml, openapi/unkey-apis-api-openapi.yml, openapi/unkey-deploy-api-openapi.yml,\n  openapi/unkey-identities-api-openapi.yml, openapi/unkey-keys-api-openapi.yml, openapi/unkey-liveness-api-openapi.yml,\n  openapi/unkey-permissions-api-openapi.yml, openapi/unkey-rate-limit-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 42\n  by_action_class:\n    connected: 14\n    acting: 28\n  by_consequence:\n    read: 14\n    write: 24\n    physical: 1\n    safety-critical: 3\n  human_in_the_loop_required: 3\noperations:\n- path: /v2/analytics.getVerifications\n  method: post\n  operationId: analytics.getVerifications\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/apis.createApi\n  method: post\n  operationId: apis.createApi\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/apis.deleteApi\n  method: post\n  operationId: apis.deleteApi\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/apis.getApi\n  method: post\n  operationId: apis.getApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v2/apis.listKeys\n  method: post\n  operationId: apis.listKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/deploy.createDeployment\n  method: post\n  operationId: deploy.createDeployment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/deploy.getDeployment\n  method: post\n  operationId: deploy.getDeployment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/identities.createIdentity\n  method: post\n  operationId: identities.createIdentity\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/identities.deleteIdentity\n  method: post\n  operationId: identities.deleteIdentity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/identities.getIdentity\n  method: post\n  operationId: identities.getIdentity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/identities.listIdentities\n  method: post\n  operationId: identities.listIdentities\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/identities.updateIdentity\n  method: post\n  operationId: identities.updateIdentity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/keys.addPermissions\n  method: post\n  operationId: keys.addPermissions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/keys.addRoles\n  method: post\n  operationId: keys.addRoles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/keys.createKey\n  method: post\n  operationId: keys.createKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/keys.deleteKey\n  method: post\n  operationId: keys.deleteKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/keys.getKey\n  method: post\n  operationId: keys.getKey\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/keys.migrateKeys\n  method: post\n  operationId: keys.migrateKeys\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/keys.removePermissions\n  method: post\n  operationId: keys.removePermissions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/keys.removeRoles\n  method: post\n  operationId: keys.removeRoles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/keys.rerollKey\n  method: post\n  operationId: keys.rerollKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/keys.setPermissions\n  method: post\n  operationId: keys.setPermissions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/keys.setRoles\n  method: post\n  operationId: keys.setRoles\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/keys.updateCredits\n  method: post\n  operationId: keys.updateCredits\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/keys.updateKey\n  method: post\n  operationId: keys.updateKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/keys.verifyKey\n  method:\
  \ post\n  operationId: keys.verifyKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/keys.whoami\n  method: post\n  operationId: keys.whoami\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/liveness\n  method: get\n  operationId: liveness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/permissions.createPermission\n  method: post\n  operationId: permissions.createPermission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/permissions.createRole\n  method: post\n  operationId: permissions.createRole\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/permissions.deletePermission\n  method: post\n  operationId: permissions.deletePermission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/permissions.deleteRole\n  method: post\n  operationId: permissions.deleteRole\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/permissions.getPermission\n  method: post\n  operationId: permissions.getPermission\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/permissions.getRole\n  method: post\n  operationId: permissions.getRole\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/permissions.listPermissions\n  method: post\n  operationId: permissions.listPermissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/permissions.listRoles\n  method: post\n\
  \  operationId: permissions.listRoles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/ratelimit.deleteOverride\n  method: post\n  operationId: ratelimit.deleteOverride\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v2/ratelimit.getOverride\n  method: post\n  operationId: ratelimit.getOverride\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path:\
  \ /v2/ratelimit.limit\n  method: post\n  operationId: ratelimit.limit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/ratelimit.listOverrides\n  method: post\n  operationId: ratelimit.listOverrides\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/ratelimit.multiLimit\n  method: post\n  operationId: ratelimit.multiLimit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/ratelimit.setOverride\n  method: post\n\
  \  operationId: ratelimit.setOverride\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/unkey/agentic-access/unkey-agentic-access.yml
summary_line: 42 operations · 28 acting · 3 human-in-the-loop
tags:
- APIKeys
- Rate Limiting
- Authentication
- Developer Platform
- Access Control
- Identity
- Analytics
---
