---
acting_count: 37
action_class_counts:
  acting: 37
  connected: 22
api_specs:
- filename: swaggerhub-domains-api-openapi.yml
  format: yaml
  label: SwaggerHub Domains API
  slug: swaggerhub-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swaggerhub/openapi/swaggerhub-domains-api-openapi.yml
- filename: swaggerhub-integrations-api-openapi.yml
  format: yaml
  label: SwaggerHub Integrations API
  slug: swaggerhub-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swaggerhub/openapi/swaggerhub-integrations-api-openapi.yml
- filename: swaggerhub-organizations-api-openapi.yml
  format: yaml
  label: SwaggerHub Organizations API
  slug: swaggerhub-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swaggerhub/openapi/swaggerhub-organizations-api-openapi.yml
- filename: swaggerhub-projects-api-openapi.yml
  format: yaml
  label: SwaggerHub Projects API
  slug: swaggerhub-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swaggerhub/openapi/swaggerhub-projects-api-openapi.yml
- filename: swaggerhub-search-api-openapi.yml
  format: yaml
  label: SwaggerHub Search API
  slug: swaggerhub-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swaggerhub/openapi/swaggerhub-search-api-openapi.yml
- filename: swaggerhub-settings-api-openapi.yml
  format: yaml
  label: SwaggerHub Settings API
  slug: swaggerhub-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swaggerhub/openapi/swaggerhub-settings-api-openapi.yml
- filename: swaggerhub-standardization-api-openapi.yml
  format: yaml
  label: SwaggerHub Standardization API
  slug: swaggerhub-standardization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swaggerhub/openapi/swaggerhub-standardization-api-openapi.yml
- filename: swaggerhub-teams-api-openapi.yml
  format: yaml
  label: SwaggerHub Teams API
  slug: swaggerhub-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swaggerhub/openapi/swaggerhub-teams-api-openapi.yml
- filename: swaggerhub-apis-api-openapi.yml
  format: yaml
  label: SwaggerHub APIs API
  slug: swaggerhub-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swaggerhub/openapi/swaggerhub-apis-api-openapi.yml
- filename: swaggerhub-templates-api-openapi.yml
  format: yaml
  label: SwaggerHub Templates API
  slug: swaggerhub-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swaggerhub/openapi/swaggerhub-templates-api-openapi.yml
- filename: swaggerhub-api-references-api-openapi.yml
  format: yaml
  label: SwaggerHub API References API
  slug: swaggerhub-api-references-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swaggerhub/openapi/swaggerhub-api-references-api-openapi.yml
- filename: swaggerhub-notifications-api-openapi.yml
  format: yaml
  label: SwaggerHub Notifications API
  slug: swaggerhub-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swaggerhub/openapi/swaggerhub-notifications-api-openapi.yml
consequence_counts:
  read: 22
  write: 37
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SwaggerHub Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 59
overview: 'SwaggerHub exposes 59 API operations that an AI agent could call, of which 37 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read and 37 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SwaggerHub
provider_slug: swaggerhub
slug: swaggerhub-agentic-access
source_filename: swaggerhub-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/swaggerhub-apis-api-openapi.yml, openapi/swaggerhub-domains-api-openapi.yml,\n  openapi/swaggerhub-integrations-api-openapi.yml, openapi/swaggerhub-organizations-api-openapi.yml,\n  openapi/swaggerhub-projects-api-openapi.yml, openapi/swaggerhub-search-api-openapi.yml, openapi/swaggerhub-settings-api-openapi.yml,\n  openapi/swaggerhub-standardization-api-openapi.yml, openapi/swaggerhub-teams-api-openapi.yml,\n  openapi/swaggerhub-templates-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 59\n  by_action_class:\n    connected: 22\n    acting: 37\n  by_consequence:\n    read: 22\n    write: 37\n  human_in_the_loop_required: 0\noperations:\n- path: /apis/{owner}\n  method:\
  \ get\n  operationId: getOwnerApis\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apis/{owner}/{api}\n  method: get\n  operationId: getApiVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apis/{owner}/{api}\n  method: post\n  operationId: createOrUpdateApi\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apis/{owner}/{api}\n  method: delete\n  operationId: deleteApi\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apis/{owner}/{api}/rename\n  method: post\n  operationId: renameApi\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apis/{owner}/{api}/{version}\n  method: get\n  operationId: getApiDefinition\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apis/{owner}/{api}/{version}\n  method: delete\n  operationId: deleteApiVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /apis/{owner}/{api}/{version}/swagger.json\n  method: get\n  operationId: getApiDefinitionJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apis/{owner}/{api}/{version}/swagger.yaml\n  method: get\n  operationId: getApiDefinitionYaml\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apis/{owner}/{api}/{version}/fork\n  method: post\n  operationId: forkApiVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apis/{owner}/{api}/{version}/clone\n  method: post\n  operationId:\
  \ cloneApiVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apis/{owner}/{api}/{version}/comments\n  method: get\n  operationId: getApiComments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apis/{owner}/{api}/{version}/comments\n  method: post\n  operationId: addApiComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domains/{owner}/{domain}\n  method: get\n  operationId: getDomainVersions\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains/{owner}/{domain}\n  method: post\n  operationId: createOrUpdateDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domains/{owner}/{domain}\n  method: delete\n  operationId: deleteDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apis/{owner}/{api}/{version}/integrations\n  method: get\n  operationId: listIntegrations\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apis/{owner}/{api}/{version}/integrations\n  method: post\n  operationId: createIntegration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apis/{owner}/{api}/{version}/integrations/{integrationId}\n  method: delete\n  operationId: deleteIntegration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apis/{owner}/{api}/{version}/integrations/{integrationId}/execute\n  method: post\n  operationId: executeIntegration\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orgs/{org}/members\n  method: get\n  operationId: getOrganizationMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orgs/{org}/members\n  method: post\n  operationId: addOrganizationMembers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orgs/{org}/members/{user}\n  method: delete\n  operationId: removeOrganizationMember\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orgs/{org}/members/{user}\n  method: put\n  operationId: updateOrganizationMemberRole\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{owner}\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{owner}\n  method: post\n  operationId: createProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n  \
  \  audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{owner}/{projectId}\n  method: get\n  operationId: getProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{owner}/{projectId}\n  method: delete\n  operationId: deleteProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /specs\n  method: get\n  operationId: searchSpecs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apis/{owner}/{api}/{version}/settings/lifecycle\n\
  \  method: get\n  operationId: getLifecycleSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apis/{owner}/{api}/{version}/settings/lifecycle\n  method: put\n  operationId: updateLifecycleSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /standardization/spectral-rulesets/{owner}/{name}/zip\n  method: get\n  operationId: getSpectralRulesetBundle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /standardization/spectral-rulesets/{owner}/{name}/zip\n  method: put\n  operationId: uploadSpectralRulesetBundle\n  x-agentic-access:\n  \
  \  action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orgs/{org}/teams\n  method: get\n  operationId: getOrganizationTeams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orgs/{org}/teams\n  method: post\n  operationId: createTeam\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orgs/{org}/teams/{team}/members\n  method: get\n  operationId: getTeamMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orgs/{org}/teams/{team}/members\n  method: post\n  operationId: addTeamMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orgs/{org}/teams/{team}/members/{user}\n  method: delete\n  operationId: removeTeamMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates/{owner}/{templateId}\n  method: post\n  operationId: saveTemplateDefinition\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates/{owner}/{templateId}\n  method: delete\n  operationId: deleteTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates/{owner}/{templateId}/{version}\n  method: get\n  operationId: getTemplateDefinition\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates/{owner}/{templateId}/{version}\n  method: delete\n  operationId: deleteTemplateVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates\n  method: get\n  operationId: getTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates/{owner}/{templateId}/{version}/settings/private\n  method: get\n  operationId: getTemplatePrivateSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates/{owner}/{templateId}/{version}/settings/private\n  method: put\n  operationId: setTemplatePrivateSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n  \
  \    - abnormal\n      - high-value\n    audit: required\n- path: /templates/{owner}/{templateId}/{version}/fork\n  method: post\n  operationId: forkTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates/{owner}/{templateId}/{version}/settings/lifecycle\n  method: get\n  operationId: getTemplateLifecycleSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates/{owner}/{templateId}/{version}/settings/lifecycle\n  method: put\n  operationId: setTemplateLifecycleSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates/{owner}/{templateId}/rename\n  method: post\n  operationId: renameTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates/{owner}/{templateId}/{version}/comments\n  method: get\n  operationId: getTemplateComments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates/{owner}/{templateId}/{version}/comments\n  method: post\n  operationId: addTemplateComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates/{owner}/{templateId}/{version}/comments/batch\n  method: post\n  operationId: updateTemplateComments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates/{owner}/{templateId}/{version}/comments/{comment}\n  method: delete\n  operationId: deleteTemplateComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates/{owner}/{templateId}/{version}/comments/{comment}\n\
  \  method: patch\n  operationId: updateTemplateComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates/{owner}/{templateId}/{version}/comments/{comment}/status/{status}\n  method: put\n  operationId: setTemplateCommentStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates/{owner}/{templateId}/{version}/comments/{comment}/replies\n  method: post\n  operationId: addTemplateCommentReply\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates/{owner}/{templateId}/{version}/comments/{comment}/replies/{reply}\n  method: delete\n  operationId: deleteTemplateCommentReply\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates/{owner}/{templateId}/{version}/comments/{comment}/replies/{reply}\n  method: patch\n  operationId: updateTemplateCommentReply\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /specs\n  method: get\n  operationId: searchApisAndDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/swaggerhub/agentic-access/swaggerhub-agentic-access.yml
summary_line: 59 operations · 37 acting
tags:
- API Design
- API Management
- API Registry
- Developer Tools
- Documentation
- OpenAPI
- SmartBear
---
