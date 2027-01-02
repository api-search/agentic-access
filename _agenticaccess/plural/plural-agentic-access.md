---
acting_count: 36
action_class_counts:
  acting: 36
  connected: 50
api_specs:
- filename: plural-agent-api-openapi.yml
  format: yaml
  label: Plural Agent API
  slug: plural-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-agent-api-openapi.yml
- filename: plural-catalog-api-openapi.yml
  format: yaml
  label: Plural Catalog API
  slug: plural-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-catalog-api-openapi.yml
- filename: plural-cluster-api-openapi.yml
  format: yaml
  label: Plural Cluster API
  slug: plural-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-cluster-api-openapi.yml
- filename: plural-cluster-upgrade-api-openapi.yml
  format: yaml
  label: Plural Cluster Upgrade API
  slug: plural-cluster-upgrade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-cluster-upgrade-api-openapi.yml
- filename: plural-global-api-openapi.yml
  format: yaml
  label: Plural Global API
  slug: plural-global-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-global-api-openapi.yml
- filename: plural-pipelines-api-openapi.yml
  format: yaml
  label: Plural Pipelines API
  slug: plural-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-pipelines-api-openapi.yml
- filename: plural-prautomation-api-openapi.yml
  format: yaml
  label: Plural Prautomation API
  slug: plural-prautomation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-prautomation-api-openapi.yml
- filename: plural-projects-api-openapi.yml
  format: yaml
  label: Plural Projects API
  slug: plural-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-projects-api-openapi.yml
- filename: plural-pullrequest-api-openapi.yml
  format: yaml
  label: Plural Pullrequest API
  slug: plural-pullrequest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-pullrequest-api-openapi.yml
- filename: plural-repos-api-openapi.yml
  format: yaml
  label: Plural Repos API
  slug: plural-repos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-repos-api-openapi.yml
- filename: plural-scm-api-openapi.yml
  format: yaml
  label: Plural Scm API
  slug: plural-scm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-scm-api-openapi.yml
- filename: plural-sentinel-api-openapi.yml
  format: yaml
  label: Plural Sentinel API
  slug: plural-sentinel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-sentinel-api-openapi.yml
- filename: plural-service-accounts-api-openapi.yml
  format: yaml
  label: Plural Service Accounts API
  slug: plural-service-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-service-accounts-api-openapi.yml
- filename: plural-service-api-openapi.yml
  format: yaml
  label: Plural Service API
  slug: plural-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-service-api-openapi.yml
- filename: plural-stacks-api-openapi.yml
  format: yaml
  label: Plural Stacks API
  slug: plural-stacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-stacks-api-openapi.yml
- filename: plural-user-api-openapi.yml
  format: yaml
  label: Plural User API
  slug: plural-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-user-api-openapi.yml
- filename: plural-workbench-api-openapi.yml
  format: yaml
  label: Plural Workbench API
  slug: plural-workbench-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-workbench-api-openapi.yml
consequence_counts:
  read: 50
  write: 36
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Plural Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 86
overview: 'Plural exposes 86 API operations that an AI agent could call, of which 36 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 50 read and 36 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Plural
provider_slug: plural
slug: plural-agentic-access
source_filename: plural-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/plural-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 86\n  by_action_class:\n    connected: 50\n    acting: 36\n  by_consequence:\n    read: 50\n    write: 36\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/api/ai/runs\n  method: get\n  operationId: ListAgentRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/ai/runs\n  method: post\n  operationId: CreateAgentRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api/ai/runs/{id}\n  method: get\n  operationId: GetAgentRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/ai/runtimes\n  method: get\n  operationId: ListAgentRuntimes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/ai/runtimes/{id}\n  method: get\n  operationId: GetAgentRuntime\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/ai/sentinelruns/{id}\n  method: get\n  operationId: GetSentinelRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/ai/sentinels\n\
  \  method: get\n  operationId: ListSentinels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/ai/sentinels/name\n  method: get\n  operationId: GetSentinelByName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/ai/sentinels/{id}\n  method: get\n  operationId: GetSentinel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/ai/sentinels/{id}/trigger\n  method: post\n  operationId: TriggerSentinel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/api/ai/sentinels/{sentinel_id}/runs\n  method: get\n  operationId: ListSentinelRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/ai/sessions\n  method: get\n  operationId: ListAgentSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/ai/sessions\n  method: post\n  operationId: CreateAgentSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api/ai/sessions/{id}\n  method: get\n  operationId: GetAgentSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/ai/workbenches\n  method: get\n  operationId: ListWorkbenches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/ai/workbenches/jobs/{id}\n  method: get\n  operationId: GetWorkbenchJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/ai/workbenches/jobs/{id}/prompts\n  method: post\n  operationId: CreateQueuedPrompt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api/ai/workbenches/name\n  method: get\n  operationId: GetWorkbenchByName\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/ai/workbenches/prompts/{id}\n  method: delete\n  operationId: DeleteQueuedPrompt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api/ai/workbenches/{id}\n  method: get\n  operationId: GetWorkbench\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/ai/workbenches/{id}/jobs\n  method: get\n  operationId: ListWorkbenchJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/ai/workbenches/{id}/jobs\n\
  \  method: post\n  operationId: CreateWorkbenchJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api/cd/clusters\n  method: get\n  operationId: ListClusters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/cd/clusters\n  method: post\n  operationId: CreateCluster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api/cd/clusters/{id}\n  method: delete\n  operationId: DeleteCluster\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api/cd/clusters/{id}\n  method: get\n  operationId: GetCluster\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/cd/clusters/{id}\n  method: put\n  operationId: UpdateCluster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api/cd/clusters/{id}/upgrade\n  method: post\n  operationId: CreateClusterUpgrade\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api/cd/clusterupgrade/{id}\n  method: get\n  operationId: GetClusterUpgrade\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/cd/git/repositories\n  method: get\n  operationId: ListGitRepositories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/cd/git/repositories\n  method: post\n  operationId: CreateGitRepository\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/api/cd/git/repositories/url\n  method: get\n  operationId: GetGitRepositoryByUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/cd/git/repositories/{id}\n  method: delete\n  operationId: DeleteGitRepository\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api/cd/git/repositories/{id}\n  method: get\n  operationId: GetGitRepository\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/cd/git/repositories/{id}\n  method: put\n  operationId: UpdateGitRepository\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api/cd/globalservices\n  method: get\n  operationId: ListGlobalServices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/cd/globalservices\n  method: post\n  operationId: CreateGlobalService\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api/cd/globalservices/{id}\n  method: delete\n  operationId: DeleteGlobalService\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api/cd/globalservices/{id}\n  method: get\n  operationId: GetGlobalService\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/cd/globalservices/{id}\n  method: put\n  operationId: UpdateGlobalService\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api/cd/globalservices/{id}/sync\n  method: post\n  operationId: SyncGlobalService\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api/cd/helm/repositories\n  method: get\n  operationId: ListHelmRepositories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/cd/helm/repositories\n  method: post\n  operationId: UpsertHelmRepository\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api/cd/helm/repositories/url\n  method: get\n  operationId: GetHelmRepositoryByUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/api/cd/helm/repositories/{id}\n  method: get\n  operationId: GetHelmRepository\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/cd/pipelines\n  method: get\n  operationId: ListPipelines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/cd/pipelines/name\n  method: get\n  operationId: GetPipelineByName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/cd/pipelines/{id}\n  method: get\n  operationId: GetPipeline\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/cd/pipelines/{id}/trigger\n  method: post\n  operationId:\
  \ TriggerPipeline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api/cd/services\n  method: get\n  operationId: ListServices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/cd/services\n  method: post\n  operationId: CreateService\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api/cd/services/{id}\n  method: delete\n  operationId: DeleteService\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api/cd/services/{id}\n  method: get\n  operationId: GetService\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/cd/services/{id}\n  method: put\n  operationId: UpdateService\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api/me\n  method: get\n  operationId: Me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/api/projects\n  method: get\n  operationId: ListProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/projects/{id}\n  method: get\n  operationId: GetProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/scm/catalogs\n  method: get\n  operationId: ListCatalogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/scm/catalogs\n  method: post\n  operationId: UpsertCatalog\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/api/scm/catalogs/{catalog_id}/prautomations\n  method: get\n  operationId: ListPrAutomationsForCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/scm/catalogs/{id}\n  method: delete\n  operationId: DeleteCatalog\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api/scm/catalogs/{id}\n  method: get\n  operationId: GetCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/scm/catalogs/{id}\n  method: put\n  operationId: UpdateCatalog\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api/scm/connections\n  method: get\n  operationId: ListScmConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/scm/connections\n  method: post\n  operationId: CreateScmConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api/scm/connections/{id}\n  method: delete\n  operationId: DeleteScmConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api/scm/connections/{id}\n  method: get\n  operationId: GetScmConnection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/scm/connections/{id}\n  method: put\n  operationId: UpdateScmConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api/scm/prautomations\n  method: get\n  operationId: ListPrAutomations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/api/scm/prautomations/name\n  method: get\n  operationId: GetPrAutomationByName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/scm/prautomations/{id}\n  method: get\n  operationId: GetPrAutomation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/scm/prautomations/{id}/invoke\n  method: post\n  operationId: InvokePrAutomation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api/scm/pullrequests\n  method: get\n  operationId: ListPullRequests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/scm/pullrequests/{id}\n  method: get\n  operationId: GetPullRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/serviceaccounts\n  method: get\n  operationId: ListServiceAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/serviceaccounts/email/{email}\n  method: get\n  operationId: GetServiceAccountByEmail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/serviceaccounts/{id}\n  method: get\n  operationId: GetServiceAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/api/serviceaccounts/{id}/token\n  method: post\n  operationId: CreateServiceAccountAccessToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api/stacks\n  method: get\n  operationId: ListStacks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/stacks\n  method: post\n  operationId: CreateStack\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api/stacks/{id}\n  method: delete\n\
  \  operationId: DeleteStack\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api/stacks/{id}\n  method: get\n  operationId: GetStack\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api/stacks/{id}\n  method: put\n  operationId: UpdateStack\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api/stacks/{id}/restore\n  method: put\n  operationId: RestoreStack\n  x-agentic-access:\n    action-class: acting\n \
  \   consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api/stacks/{id}/resync\n  method: post\n  operationId: ResyncStack\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api/stacks/{id}/trigger\n  method: post\n  operationId: TriggerStackRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/plural/agentic-access/plural-agentic-access.yml
summary_line: 86 operations · 36 acting
tags:
- Company
- Kubernetes
- DevOps
- Infrastructure as Code
- Continuous Deployment
- GitOps
- Platform Engineering
- AI Agents
- Fleet Management
---
