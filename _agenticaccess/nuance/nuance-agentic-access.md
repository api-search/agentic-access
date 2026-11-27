---
acting_count: 48
action_class_counts:
  acting: 48
  connected: 49
api_specs:
- filename: nuance-application-configurations-api-openapi.yml
  format: yaml
  label: Nuance Application Configurations API
  slug: nuance-application-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuance/openapi/nuance-application-configurations-api-openapi.yml
- filename: nuance-applications-api-openapi.yml
  format: yaml
  label: Nuance Applications API
  slug: nuance-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuance/openapi/nuance-applications-api-openapi.yml
- filename: nuance-bots-api-openapi.yml
  format: yaml
  label: Nuance Bots API
  slug: nuance-bots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuance/openapi/nuance-bots-api-openapi.yml
- filename: nuance-builds-api-openapi.yml
  format: yaml
  label: Nuance Builds API
  slug: nuance-builds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuance/openapi/nuance-builds-api-openapi.yml
- filename: nuance-data-hosts-api-openapi.yml
  format: yaml
  label: Nuance Data Hosts API
  slug: nuance-data-hosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuance/openapi/nuance-data-hosts-api-openapi.yml
- filename: nuance-data-types-api-openapi.yml
  format: yaml
  label: Nuance Data Types API
  slug: nuance-data-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuance/openapi/nuance-data-types-api-openapi.yml
- filename: nuance-deployment-flows-api-openapi.yml
  format: yaml
  label: Nuance Deployment Flows API
  slug: nuance-deployment-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuance/openapi/nuance-deployment-flows-api-openapi.yml
- filename: nuance-engine-packs-api-openapi.yml
  format: yaml
  label: Nuance Engine Packs API
  slug: nuance-engine-packs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuance/openapi/nuance-engine-packs-api-openapi.yml
- filename: nuance-entities-api-openapi.yml
  format: yaml
  label: Nuance Entities API
  slug: nuance-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuance/openapi/nuance-entities-api-openapi.yml
- filename: nuance-environment-configurations-api-openapi.yml
  format: yaml
  label: Nuance Environment Configurations API
  slug: nuance-environment-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuance/openapi/nuance-environment-configurations-api-openapi.yml
- filename: nuance-environments-api-openapi.yml
  format: yaml
  label: Nuance Environments API
  slug: nuance-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuance/openapi/nuance-environments-api-openapi.yml
- filename: nuance-geographies-api-openapi.yml
  format: yaml
  label: Nuance Geographies API
  slug: nuance-geographies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuance/openapi/nuance-geographies-api-openapi.yml
- filename: nuance-intents-api-openapi.yml
  format: yaml
  label: Nuance Intents API
  slug: nuance-intents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuance/openapi/nuance-intents-api-openapi.yml
- filename: nuance-jobs-api-openapi.yml
  format: yaml
  label: Nuance Jobs API
  slug: nuance-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuance/openapi/nuance-jobs-api-openapi.yml
- filename: nuance-language-topics-api-openapi.yml
  format: yaml
  label: Nuance Language Topics API
  slug: nuance-language-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuance/openapi/nuance-language-topics-api-openapi.yml
- filename: nuance-ontology-api-openapi.yml
  format: yaml
  label: Nuance Ontology API
  slug: nuance-ontology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuance/openapi/nuance-ontology-api-openapi.yml
- filename: nuance-organizations-api-openapi.yml
  format: yaml
  label: Nuance Organizations API
  slug: nuance-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuance/openapi/nuance-organizations-api-openapi.yml
- filename: nuance-projects-api-openapi.yml
  format: yaml
  label: Nuance Projects API
  slug: nuance-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuance/openapi/nuance-projects-api-openapi.yml
- filename: nuance-samples-api-openapi.yml
  format: yaml
  label: Nuance Samples API
  slug: nuance-samples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuance/openapi/nuance-samples-api-openapi.yml
- filename: nuance-snapshots-api-openapi.yml
  format: yaml
  label: Nuance Snapshots API
  slug: nuance-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuance/openapi/nuance-snapshots-api-openapi.yml
- filename: nuance-version-api-openapi.yml
  format: yaml
  label: Nuance Version API
  slug: nuance-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuance/openapi/nuance-version-api-openapi.yml
- filename: nuance-versions-api-openapi.yml
  format: yaml
  label: Nuance Versions API
  slug: nuance-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuance/openapi/nuance-versions-api-openapi.yml
- filename: nuance-voices-api-openapi.yml
  format: yaml
  label: Nuance Voices API
  slug: nuance-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuance/openapi/nuance-voices-api-openapi.yml
consequence_counts:
  physical: 1
  read: 49
  safety-critical: 1
  write: 46
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Nuance Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v4/app-configs/{configId}/.override
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v4/app-configs/{configId}/.deploy
operation_count: 97
overview: 'Nuance exposes 97 API operations that an AI agent could call, of which 48 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 49 read, 46 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Nuance
provider_slug: nuance
slug: nuance-agentic-access
source_filename: nuance-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/nuance-mix-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 97\n  by_action_class:\n    connected: 49\n    acting: 48\n  by_consequence:\n    read: 49\n    write: 46\n    safety-critical: 1\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v4/version\n  method: get\n  operationId: MixAPI_GetVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/geographies\n  method: get\n  operationId: MixAPI_ListGeographies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n   \
  \ token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/jobs/{jobId}\n  method: get\n  operationId: MixAPI_GetJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/jobs/{jobId}\n  method: delete\n  operationId: MixAPI_DeleteJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/jobs\n  method: get\n  operationId: MixAPI_ListProjectJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n\
  - path: /v4/organizations\n  method: get\n  operationId: MixAPI_ListOrganizations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/organizations/{orgId}/language-topics\n  method: get\n  operationId: MixAPI_ListLanguageTopics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/organizations/{orgId}/environments\n  method: get\n  operationId: MixAPI_ListEnvironments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/organizations/{orgId}/deployment-flows\n  method: get\n  operationId: MixAPI_ListDeploymentFlows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n   \
  \ subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/organizations/{orgId}/bots\n  method: get\n  operationId: MixAPI_ListBots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/bots/{botId}/credentials\n  method: get\n  operationId: MixAPI_ListBotCredentials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/bots/{botId}/configs\n  method: get\n  operationId: MixAPI_ListBotConfigs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/bots/{botId}/configs/{configId}/interface\n  method: get\n  operationId: MixAPI_GetBotConfigInterface\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/projects\n  method: get\n  operationId: MixAPI_ListExtendedProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/.datapack\n  method: put\n  operationId: MixAPI_UpdateProjectDatapack\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/organizations/{orgId}/projects\n  method: get\n  operationId: MixAPI_ListProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/organizations/{orgId}/projects\n  method: post\n  operationId: MixAPI_CreateProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/copilot-answers/.configure\n  method: post\n  operationId: MixAPI_ConfigureCopilotAnswers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}\n  method: get\n  operationId: MixAPI_GetProject\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}\n  method: delete\n  operationId: MixAPI_DeleteProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/.rename\n  method: put\n  operationId: MixAPI_RenameProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/organizations/{orgId}/engine-packs\n\
  \  method: get\n  operationId: MixAPI_ListEnginePacks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/.export\n  method: get\n  operationId: MixAPI_ExportProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/.replace\n  method: post\n  operationId: MixAPI_ReplaceProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/metadata/.export\n  method: get\n  operationId: MixAPI_ExportProjectMetadata\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/ontology/.export\n  method: get\n  operationId: MixAPI_ExportProjectOntology\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/ontology/.append\n  method: put\n  operationId: MixAPI_AppendProjectOntology\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/intents/{intentName}/samples/.export\n  method: get\n  operationId: MixAPI_ExportProjectIntentSamples\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/intents/{intentName}/samples/.append\n  method: put\n  operationId: MixAPI_AppendProjectIntentSamples\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/intents/{intentName}/samples/.replace\n  method: post\n  operationId: MixAPI_ReplaceProjectIntentSamples\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/intents\n  method: get\n  operationId: MixAPI_ListIntents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/intents\n  method: post\n  operationId: MixAPI_CreateIntent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/intents/{intentName}\n  method: get\n  operationId: MixAPI_GetIntent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/intents/{intentName}\n\
  \  method: delete\n  operationId: MixAPI_DeleteIntent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/intents/{intentName}/.rename\n  method: put\n  operationId: MixAPI_RenameIntent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/entities\n  method: get\n  operationId: MixAPI_ListEntities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/entities\n  method: post\n  operationId: MixAPI_CreateEntity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/data-types\n  method: get\n  operationId: MixAPI_ListDataTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/ontology/entity-types\n  method: get\n  operationId: MixAPI_ListEntityTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/entities/{entityName}\n\
  \  method: get\n  operationId: MixAPI_GetEntity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/entities/{entityName}\n  method: delete\n  operationId: MixAPI_DeleteEntity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/entities/{entityName}\n  method: put\n  operationId: MixAPI_UpdateEntity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/entities/{entityName}/.rename\n  method: put\n  operationId: MixAPI_RenameEntity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/entities/{entityName}/.type\n  method: put\n  operationId: MixAPI_ChangeEntityType\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/entities/{entityName}/grammars/.export\n  method: get\n  operationId: MixAPI_ExportRuleBasedGrammars\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/entities/{entityName}/grammars/.replace\n  method: post\n  operationId: MixAPI_ReplaceRuleBasedGrammars\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/entities/{entityName}/literals/.export\n  method: get\n  operationId: MixAPI_ExportEntityLiterals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/entities/{entityName}/literals/.append\n  method:\
  \ put\n  operationId: MixAPI_AppendEntityLiterals\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/entities/{entityName}/literals/.replace\n  method: post\n  operationId: MixAPI_ReplaceEntityLiterals\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/.build\n  method: post\n  operationId: MixAPI_BuildProjectModel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/builds\n  method: get\n  operationId: MixAPI_ListBuilds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/builds/.latest\n  method: get\n  operationId: MixAPI_ListLatestBuilds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/builds/{buildLabel}\n  method: get\n  operationId: MixAPI_GetBuild\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/builds/{buildLabel}\n\
  \  method: delete\n  operationId: MixAPI_DeleteBuild\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/builds/{buildLabel}/.download\n  method: get\n  operationId: MixAPI_DownloadBuild\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/builds/{buildLabel}/data-hosts\n  method: get\n  operationId: MixAPI_ListDataHosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/apps/{applicationId}/projects/{projectId}/data-hosts/.latest\n  method: get\n  operationId: MixAPI_ListLatestDataHosts\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/env-configs/{label}\n  method: delete\n  operationId: MixAPI_DeleteProjectEnvironmentConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/env-configs/{label}\n  method: put\n  operationId: MixAPI_SetProjectEnvironmentConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n    scope:\n    - mix-api\n- path: /v4/environments/{environmentId}/geographies/{environmentGeographyId}/configs/{label}\n  method: delete\n  operationId: MixAPI_DeleteEnvironmentConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/environments/{environmentId}/geographies/{environmentGeographyId}/configs/{label}\n  method: put\n  operationId: MixAPI_SetEnvironmentConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/env-configs\n\
  \  method: get\n  operationId: MixAPI_GetEnvironmentConfigurations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/organizations/{orgId}/apps\n  method: get\n  operationId: MixAPI_ListApplications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/apps\n  method: get\n  operationId: MixAPI_ListApplicationsV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/apps/{applicationId}/credentials\n  method: get\n  operationId: MixAPI_ListApplicationCredentials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n  \
  \  audit: none\n    scope:\n    - mix-api\n- path: /v4/apps/{applicationId}/app-configs\n  method: get\n  operationId: MixAPI_ListApplicationConfigs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/apps/{applicationId}/app-configs\n  method: post\n  operationId: MixAPI_CreateApplicationConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/app-configs/{configId}\n  method: get\n  operationId: MixAPI_GetApplicationConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n\
  - path: /v4/app-configs/{configId}\n  method: delete\n  operationId: MixAPI_DeleteApplicationConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/app-configs/{configId}\n  method: put\n  operationId: MixAPI_UpdateApplicationConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/app-configs/{configId}/.override\n  method: post\n  operationId: MixAPI_OverrideApplicationConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/app-configs/{configId}/.download\n  method: get\n  operationId: MixAPI_DownloadApplicationConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/app-configs/{configId}/.deploy\n  method: put\n  operationId: MixAPI_DeployApplicationConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    -\
  \ mix-api\n- path: /v4/app-configs/{configId}/.undeploy\n  method: put\n  operationId: MixAPI_UndeployApplicationConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/.lock\n  method: get\n  operationId: MixAPI_GetProjectLock\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/.lock\n  method: delete\n  operationId: MixAPI_UnlockProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/.lock\n  method: put\n  operationId: MixAPI_LockProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/.unlock\n  method: put\n  operationId: MixAPI_ReleaseProjectLock\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/projects/.locks\n  method: get\n  operationId: MixAPI_ListProjectsLocks\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/channels\n  method: post\n  operationId: MixAPI_CreateProjectChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/.channel\n  method: put\n  operationId: MixAPI_UpdateProjectChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/channels/{channelId}/.activate\n\
  \  method: put\n  operationId: MixAPI_ActivateProjectChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/channels/{channelId}/.deactivate\n  method: put\n  operationId: MixAPI_DeactivateProjectChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/channels/{channelId}/.rename\n  method: put\n  operationId: MixAPI_RenameProjectChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/organizations/{orgId}/voices\n  method: get\n  operationId: MixAPI_ListVoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/snapshots\n  method: get\n  operationId: MixAPI_ListProjectSnapshots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/snapshots\n  method: post\n  operationId: MixAPI_CreateProjectSnapshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/snapshots/{snapshotId}\n  method: get\n  operationId: MixAPI_GetProjectSnapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/snapshots/.revert\n  method: put\n  operationId: MixAPI_RevertProjectSnapshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/.status\n  method: get\n  operationId: MixAPI_GetProjectStatus\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/.version-format\n  method: post\n  operationId: MixAPI_SetProjectVersionFormat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/snapshots/{snapshotId}/versions\n  method: post\n  operationId: MixAPI_AssignVersionToSnapshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/versions\n\
  \  method: get\n  operationId: MixAPI_ListVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/versions/{versionName}\n  method: get\n  operationId: MixAPI_GetProjectVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/versions/{versionName}\n  method: delete\n  operationId: MixAPI_DeleteVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/versions/{versionName}\n  method: put\n\
  \  operationId: MixAPI_UpdateVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n- path: /v4/projects/{projectId}/versions/{versionName}/.rename\n  method: put\n  operationId: MixAPI_RenameVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mix-api\n"
source_yaml_url: https://artifacts.apis.io/nuance/agentic-access/nuance-agentic-access.yml
summary_line: 97 operations · 48 acting · 1 human-in-the-loop
tags:
- Company
- Speech Recognition
- Conversational AI
- Natural Language Understanding
- Text-to-Speech
- Speech Synthesis
- Voice
- Dialog
- gRPC
- Healthcare AI
---
