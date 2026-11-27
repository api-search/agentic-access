---
acting_count: 38
action_class_counts:
  acting: 38
  connected: 44
api_specs:
- filename: stacklok-clients-api-openapi.yml
  format: yaml
  label: Stacklok Clients API
  slug: stacklok-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacklok/openapi/stacklok-clients-api-openapi.yml
- filename: stacklok-discovery-api-openapi.yml
  format: yaml
  label: Stacklok Discovery API
  slug: stacklok-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacklok/openapi/stacklok-discovery-api-openapi.yml
- filename: stacklok-groups-api-openapi.yml
  format: yaml
  label: Stacklok Groups API
  slug: stacklok-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacklok/openapi/stacklok-groups-api-openapi.yml
- filename: stacklok-logs-api-openapi.yml
  format: yaml
  label: Stacklok Logs API
  slug: stacklok-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacklok/openapi/stacklok-logs-api-openapi.yml
- filename: stacklok-registry-api-openapi.yml
  format: yaml
  label: Stacklok Registry API
  slug: stacklok-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacklok/openapi/stacklok-registry-api-openapi.yml
- filename: stacklok-registry-servers-api-openapi.yml
  format: yaml
  label: Stacklok Registry Servers API
  slug: stacklok-registry-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacklok/openapi/stacklok-registry-servers-api-openapi.yml
- filename: stacklok-registry-skills-api-openapi.yml
  format: yaml
  label: Stacklok Registry Skills API
  slug: stacklok-registry-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacklok/openapi/stacklok-registry-skills-api-openapi.yml
- filename: stacklok-secrets-api-openapi.yml
  format: yaml
  label: Stacklok Secrets API
  slug: stacklok-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacklok/openapi/stacklok-secrets-api-openapi.yml
- filename: stacklok-skills-api-openapi.yml
  format: yaml
  label: Stacklok Skills API
  slug: stacklok-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacklok/openapi/stacklok-skills-api-openapi.yml
- filename: stacklok-system-api-openapi.yml
  format: yaml
  label: Stacklok System API
  slug: stacklok-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacklok/openapi/stacklok-system-api-openapi.yml
- filename: stacklok-version-api-openapi.yml
  format: yaml
  label: Stacklok Version API
  slug: stacklok-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacklok/openapi/stacklok-version-api-openapi.yml
- filename: stacklok-workloads-api-openapi.yml
  format: yaml
  label: Stacklok Workloads API
  slug: stacklok-workloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacklok/openapi/stacklok-workloads-api-openapi.yml
- filename: stacklok-entries-api-openapi.yml
  format: yaml
  label: Stacklok Entries API
  slug: stacklok-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacklok/openapi/stacklok-entries-api-openapi.yml
- filename: stacklok-me-api-openapi.yml
  format: yaml
  label: Stacklok Me API
  slug: stacklok-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacklok/openapi/stacklok-me-api-openapi.yml
- filename: stacklok-registries-api-openapi.yml
  format: yaml
  label: Stacklok Registries API
  slug: stacklok-registries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacklok/openapi/stacklok-registries-api-openapi.yml
- filename: stacklok-sources-api-openapi.yml
  format: yaml
  label: Stacklok Sources API
  slug: stacklok-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacklok/openapi/stacklok-sources-api-openapi.yml
consequence_counts:
  read: 44
  safety-critical: 2
  write: 36
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Stacklok Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1beta/workloads/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1beta/workloads/{name}/stop
operation_count: 82
overview: 'Stacklok exposes 82 API operations that an AI agent could call, of which 38 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 44 read, 36 write, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Stacklok
provider_slug: stacklok
slug: stacklok-agentic-access
source_filename: stacklok-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/stacklok-clients-api-openapi.yml, openapi/stacklok-discovery-api-openapi.yml,\n  openapi/stacklok-entries-api-openapi.yml, openapi/stacklok-groups-api-openapi.yml, openapi/stacklok-logs-api-openapi.yml,\n  openapi/stacklok-me-api-openapi.yml, openapi/stacklok-registries-api-openapi.yml, openapi/stacklok-registry-api-openapi.yml,\n  openapi/stacklok-registry-servers-api-openapi.yml, openapi/stacklok-registry-skills-api-openapi.yml,\n  openapi/stacklok-secrets-api-openapi.yml, openapi/stacklok-skills-api-openapi.yml, openapi/stacklok-sources-api-openapi.yml,\n  openapi/stacklok-system-api-openapi.yml, openapi/stacklok-version-api-openapi.yml, openapi/stacklok-workloads-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\n\
  summary:\n  operations: 82\n  by_action_class:\n    connected: 44\n    acting: 38\n  by_consequence:\n    read: 44\n    write: 36\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /api/v1beta/clients\n  method: get\n  operationId: getApiV1betaClients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1beta/clients\n  method: post\n  operationId: postApiV1betaClients\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1beta/clients/{name}\n  method: delete\n  operationId: deleteApiV1betaClientsByName\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1beta/clients/{name}/groups/{group}\n  method: delete\n  operationId: deleteApiV1betaClientsByNameGroupsByGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1beta/clients/register\n  method: post\n  operationId: postApiV1betaClientsRegister\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1beta/clients/unregister\n  method: post\n\
  \  operationId: postApiV1betaClientsUnregister\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1beta/discovery/clients\n  method: get\n  operationId: getApiV1betaDiscoveryClients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entries\n  method: post\n  operationId: postV1Entries\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/entries/{type}/{name}/claims\n  method: get\n  operationId: getV1EntriesByTypeByNameClaims\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entries/{type}/{name}/claims\n  method: put\n  operationId: putV1EntriesByTypeByNameClaims\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/entries/{type}/{name}/versions/{version}\n  method: delete\n  operationId: deleteV1EntriesByTypeByNameVersionsByVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1beta/groups\n  method: get\n  operationId: getApiV1betaGroups\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1beta/groups\n  method: post\n  operationId: postApiV1betaGroups\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1beta/groups/{name}\n  method: delete\n  operationId: deleteApiV1betaGroupsByName\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1beta/groups/{name}\n  method: get\n  operationId: getApiV1betaGroupsByName\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1beta/workloads/{name}/logs\n  method: get\n  operationId: getApiV1betaWorkloadsByNameLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1beta/workloads/{name}/proxy-logs\n  method: get\n  operationId: getApiV1betaWorkloadsByNameProxyLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me\n  method: get\n  operationId: getV1Me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/registries\n  method: get\n  operationId: getV1Registries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/registries/{name}\n  method: delete\n  operationId: deleteV1RegistriesByName\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/registries/{name}\n  method: get\n  operationId: getV1RegistriesByName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/registries/{name}\n  method: put\n  operationId: putV1RegistriesByName\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/registries/{name}/entries\n  method: get\n  operationId: getV1RegistriesByNameEntries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1beta/registry\n  method: get\n  operationId: getApiV1betaRegistry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1beta/registry\n  method: post\n  operationId: postApiV1betaRegistry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1beta/registry/{name}\n  method: delete\n  operationId: deleteApiV1betaRegistryByName\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1beta/registry/{name}\n  method: get\n  operationId: getApiV1betaRegistryByName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1beta/registry/{name}\n  method: put\n  operationId: putApiV1betaRegistryByName\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1beta/registry/{name}/refresh\n  method: post\n  operationId: postApiV1betaRegistryByNameRefresh\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1beta/registry/{name}/servers\n  method: get\n  operationId: getApiV1betaRegistryByNameServers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1beta/registry/{name}/servers/{serverName}\n  method: get\n  operationId: getApiV1betaRegistryByNameServersByServerName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1beta/registry/auth/login\n  method: post\n  operationId: postApiV1betaRegistryAuthLogin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1beta/registry/auth/logout\n  method: post\n  operationId: postApiV1betaRegistryAuthLogout\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /registry/{registryName}/v0.1/servers/{serverName}/versions\n  method: get\n  operationId: getRegistryByRegistryNameV01ServersByServerNameVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /registry/{registryName}/v0.1/servers/{serverName}/versions/{version}\n  method: get\n  operationId: getRegistryByRegistryNameV01ServersByServerNameVersionsByVersion\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /registry/{registryName}/v0.1/servers\n  method: get\n  operationId: getRegistryByRegistryNameV01Servers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /registry/{registryName}/v0.1/servers/{serverName}/versions/latest\n  method: get\n  operationId: getRegistryByRegistryNameV01ServersByServerNameVersionsLatest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /registry/{registryName}/v0.1/x/dev.toolhive/skills\n  method: get\n  operationId: getRegistryByRegistryNameV01XDevToolhiveSkills\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /registry/{registryName}/v0.1/x/dev.toolhive/skills/{namespace}/{skillName}\n\
  \  method: get\n  operationId: getRegistryByRegistryNameV01XDevToolhiveSkillsByNamespaceBySkillName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1beta/secrets\n  method: post\n  operationId: postApiV1betaSecrets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1beta/secrets/default\n  method: get\n  operationId: getApiV1betaSecretsDefault\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1beta/secrets/default/keys\n  method: get\n  operationId: getApiV1betaSecretsDefaultKeys\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1beta/secrets/default/keys\n  method: post\n  operationId: postApiV1betaSecretsDefaultKeys\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1beta/secrets/default/keys/{key}\n  method: delete\n  operationId: deleteApiV1betaSecretsDefaultKeysByKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1beta/secrets/default/keys/{key}\n  method: put\n  operationId: putApiV1betaSecretsDefaultKeysByKey\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1beta/skills\n  method: get\n  operationId: getApiV1betaSkills\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1beta/skills\n  method: post\n  operationId: postApiV1betaSkills\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1beta/skills/{name}\n  method: delete\n  operationId: deleteApiV1betaSkillsByName\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1beta/skills/{name}\n  method: get\n  operationId: getApiV1betaSkillsByName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1beta/skills/build\n  method: post\n  operationId: postApiV1betaSkillsBuild\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1beta/skills/builds\n  method: get\n  operationId: getApiV1betaSkillsBuilds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1beta/skills/builds/{tag}\n  method: delete\n  operationId: deleteApiV1betaSkillsBuildsByTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1beta/skills/content\n  method: get\n  operationId: getApiV1betaSkillsContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1beta/skills/push\n  method: post\n  operationId: postApiV1betaSkillsPush\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/v1beta/skills/validate\n  method: post\n  operationId: postApiV1betaSkillsValidate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /registry/{registryName}/v0.1/x/dev.toolhive/skills/{namespace}/{name}\n  method: get\n  operationId: getRegistryByRegistryNameV01XDevToolhiveSkillsByNamespaceByName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /registry/{registryName}/v0.1/x/dev.toolhive/skills/{namespace}/{name}/versions\n  method: get\n  operationId: getRegistryByRegistryNameV01XDevToolhiveSkillsByNamespaceByNameVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /registry/{registryName}/v0.1/x/dev.toolhive/skills/{namespace}/{name}/versions/{version}\n\
  \  method: get\n  operationId: getRegistryByRegistryNameV01XDevToolhiveSkillsByNamespaceByNameVersionsByVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources\n  method: get\n  operationId: getV1Sources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources/{name}\n  method: delete\n  operationId: deleteV1SourcesByName\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sources/{name}\n  method: get\n  operationId: getV1SourcesByName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources/{name}\n  method: put\n  operationId: putV1SourcesByName\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sources/{name}/entries\n  method: get\n  operationId: getV1SourcesByNameEntries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi.json\n  method: get\n  operationId: getApiOpenapiJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n \
  \   subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: getOpenapiJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1beta/version\n  method: get\n  operationId: getApiV1betaVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1beta/workloads\n  method: get\n  operationId: getApiV1betaWorkloads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1beta/workloads\n  method: post\n  operationId: postApiV1betaWorkloads\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1beta/workloads/{name}\n  method: delete\n  operationId: deleteApiV1betaWorkloadsByName\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1beta/workloads/{name}\n  method: get\n  operationId: getApiV1betaWorkloadsByName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1beta/workloads/{name}/edit\n  method: post\n  operationId: postApiV1betaWorkloadsByNameEdit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1beta/workloads/{name}/export\n  method: get\n  operationId: getApiV1betaWorkloadsByNameExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1beta/workloads/{name}/restart\n  method: post\n  operationId: postApiV1betaWorkloadsByNameRestart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1beta/workloads/{name}/status\n  method: get\n  operationId: getApiV1betaWorkloadsByNameStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v1beta/workloads/{name}/stop\n  method: post\n  operationId: postApiV1betaWorkloadsByNameStop\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1beta/workloads/{name}/upgrade\n  method: post\n  operationId: postApiV1betaWorkloadsByNameUpgrade\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1beta/workloads/{name}/upgrade-check\n  method: get\n  operationId: getApiV1betaWorkloadsByNameUpgradeCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1beta/workloads/delete\n  method: post\n  operationId: postApiV1betaWorkloadsDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1beta/workloads/restart\n  method: post\n  operationId: postApiV1betaWorkloadsRestart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1beta/workloads/stop\n  method: post\n  operationId: postApiV1betaWorkloadsStop\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1beta/workloads/upgrade-check\n  method: get\n  operationId: getApiV1betaWorkloadsUpgradeCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/stacklok/agentic-access/stacklok-agentic-access.yml
summary_line: 82 operations · 38 acting · 2 human-in-the-loop
tags:
- Company
- Open Source
- A2A
---
