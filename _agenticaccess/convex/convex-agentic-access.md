---
acting_count: 32
action_class_counts:
  acting: 32
  connected: 23
api_specs:
- filename: convex-asyncapi.yml
  format: yaml
  label: Convex Sync Protocol
  slug: sync-protocol
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/convex/asyncapi/convex-asyncapi.yml
- filename: convex-actions-api-openapi.yml
  format: yaml
  label: Convex Actions API
  slug: convex-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convex/openapi/convex-actions-api-openapi.yml
- filename: convex-deployments-api-openapi.yml
  format: yaml
  label: Convex Deployments API
  slug: convex-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convex/openapi/convex-deployments-api-openapi.yml
- filename: convex-functions-api-openapi.yml
  format: yaml
  label: Convex Functions API
  slug: convex-functions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convex/openapi/convex-functions-api-openapi.yml
- filename: convex-mutations-api-openapi.yml
  format: yaml
  label: Convex Mutations API
  slug: convex-mutations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convex/openapi/convex-mutations-api-openapi.yml
- filename: convex-projects-api-openapi.yml
  format: yaml
  label: Convex Projects API
  slug: convex-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convex/openapi/convex-projects-api-openapi.yml
- filename: convex-queries-api-openapi.yml
  format: yaml
  label: Convex Queries API
  slug: convex-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convex/openapi/convex-queries-api-openapi.yml
- filename: convex-teams-api-openapi.yml
  format: yaml
  label: Convex Teams API
  slug: convex-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convex/openapi/convex-teams-api-openapi.yml
- filename: convex-access-tokens-api-openapi.yml
  format: yaml
  label: Convex Access Tokens API
  slug: convex-access-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convex/openapi/convex-access-tokens-api-openapi.yml
- filename: convex-custom-domains-api-openapi.yml
  format: yaml
  label: Convex Custom Domains API
  slug: convex-custom-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convex/openapi/convex-custom-domains-api-openapi.yml
- filename: convex-environment-variables-api-openapi.yml
  format: yaml
  label: Convex Environment Variables API
  slug: convex-environment-variables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convex/openapi/convex-environment-variables-api-openapi.yml
- filename: convex-custom-roles-api-openapi.yml
  format: yaml
  label: Convex Custom Roles API
  slug: convex-custom-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convex/openapi/convex-custom-roles-api-openapi.yml
- filename: convex-deploy-keys-api-openapi.yml
  format: yaml
  label: Convex Deploy Keys API
  slug: convex-deploy-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convex/openapi/convex-deploy-keys-api-openapi.yml
consequence_counts:
  physical: 11
  read: 23
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Convex Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /deployments/{deployment_name}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /deployments/{deployment_name}/create_custom_domain
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /deployments/{deployment_name}/create_deploy_key
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /deployments/{deployment_name}/delete
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /deployments/{deployment_name}/delete_custom_domain
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /deployments/{deployment_name}/delete_deploy_key
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /deployments/{deployment_name}/mint_ai_gateway_jwt
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /deployments/{deployment_name}/transfer
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /projects/{project_id}/create_deployment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /projects/{project_id}/create_preview_deploy_key
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /projects/{project_id}/delete_preview_deploy_key
operation_count: 55
overview: 'Convex exposes 55 API operations that an AI agent could call, of which 32 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read, 21 write, and 11 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Convex
provider_slug: convex
slug: convex-agentic-access
source_filename: convex-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/convex-access-tokens-api-openapi.yml, openapi/convex-actions-api-openapi.yml,\n  openapi/convex-custom-domains-api-openapi.yml, openapi/convex-custom-roles-api-openapi.yml,\n  openapi/convex-deploy-keys-api-openapi.yml, openapi/convex-deployments-api-openapi.yml, openapi/convex-environment-variables-api-openapi.yml,\n  openapi/convex-functions-api-openapi.yml, openapi/convex-mutations-api-openapi.yml, openapi/convex-projects-api-openapi.yml,\n  openapi/convex-queries-api-openapi.yml, openapi/convex-teams-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 55\n  by_action_class:\n    connected: 23\n    acting: 32\n  by_consequence:\n    read: 23\n    write: 21\n    physical:\
  \ 11\n  human_in_the_loop_required: 0\noperations:\n- path: /list_personal_access_tokens\n  method: get\n  operationId: listPersonalAccessTokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /create_personal_access_token\n  method: post\n  operationId: createPersonalAccessToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /delete_personal_access_token\n  method: post\n  operationId: deletePersonalAccessToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /teams/{team_id}/list_access_tokens\n  method: get\n  operationId: listTeamAccessTokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{team_id}/delete_access_token\n  method: post\n  operationId: deleteTeamAccessToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /token_details\n  method: get\n  operationId: getTokenDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{team_id}/create_access_token\n  method: post\n  operationId: createTeamAccessToken\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/action\n  method: post\n  operationId: executeAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deployments/{deployment_name}/create_custom_domain\n  method: post\n  operationId: createCustomDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /deployments/{deployment_name}/delete_custom_domain\n  method: post\n  operationId: deleteCustomDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deployments/{deployment_name}/custom_domains\n  method: get\n  operationId: listCustomDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{team_id}/create_custom_role\n  method: post\n  operationId: createCustomRole\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{team_id}/list_custom_roles\n  method: get\n  operationId: listCustomRoles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{team_id}/update_custom_role\n  method: post\n  operationId: updateCustomRole\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{team_id}/delete_custom_role\n  method: post\n  operationId: deleteCustomRole\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deployments/{deployment_name}/create_deploy_key\n  method: post\n  operationId: createDeployKey\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deployments/{deployment_name}/list_deploy_keys\n  method: get\n  operationId: listDeployKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deployments/{deployment_name}/delete_deploy_key\n  method: post\n  operationId: deleteDeployKey\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n     \
  \ max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}/create_preview_deploy_key\n  method: post\n  operationId: createPreviewDeployKey\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}/list_preview_deploy_keys\n  method: get\n  operationId: listPreviewDeployKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/delete_preview_deploy_key\n  method: post\n  operationId: deletePreviewDeployKey\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}/list_deployments\n  method: get\n  operationId: listDeployments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/deployment\n  method: get\n  operationId: getDeploymentInProjectByProjectId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{team_id_or_slug}/projects/{project_slug}/deployment\n  method: get\n  operationId: getDeploymentInProjectByProjectSlug\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/create_deployment\n  method: post\n  operationId: createDeployment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deployments/{deployment_name}/delete\n  method: post\n  operationId: deleteDeployment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deployments/{deployment_name}\n\
  \  method: get\n  operationId: platform_get_deployment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deployments/{deployment_name}\n  method: patch\n  operationId: updateDeployment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deployments/{deployment_name}/transfer\n  method: post\n  operationId: transferDeployment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n  \
  \    - abnormal\n      - high-value\n    audit: required\n- path: /teams/{team_id}/list_deployment_classes\n  method: get\n  operationId: listDeploymentClasses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{team_id}/list_deployment_regions\n  method: get\n  operationId: listDeploymentRegions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{team_id}/list_deployments\n  method: get\n  operationId: listDeploymentsForTeam\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{team_id}/list_local_deployments\n  method: get\n  operationId: listLocalDeploymentsForTeam\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /deployments/{deployment_name}/mint_ai_gateway_jwt\n  method: post\n  operationId: mintAiGatewayJwt\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}/list_default_environment_variables\n  method: get\n  operationId: listDefaultEnvironmentVariables\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/update_default_environment_variables\n  method: post\n  operationId: updateDefaultEnvironmentVariables\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n  \
  \  audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /list_environment_variables\n  method: post\n  operationId: listEnvironmentVariables\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /update_environment_variables\n  method: post\n  operationId: updateEnvironmentVariables\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /delete_environment_variables\n  method: post\n  operationId: deleteEnvironmentVariables\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/run/{functionIdentifier}\n  method: post\n  operationId: runFunction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mutation\n  method: post\n  operationId: executeMutation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{team_id}/create_project\n  method: post\n  operationId: createProject\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}\n  method: get\n  operationId: getProjectById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}\n  method: patch\n  operationId: updateProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{team_id}/projects\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/delete\n  method: post\n  operationId: deleteProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{team_id_or_slug}/projects/{project_slug}\n  method: get\n  operationId: getProjectBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/query\n  method: post\n  operationId: executeQuery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /teams/{team_id}/list_members\n  method: get\n  operationId: listTeamMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/create_team\n  method: post\n  operationId: createTeam\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{team_id}/list_audit_log_events\n  method: get\n  operationId: listAuditLogEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{team_id}/invite_team_member\n  method: post\n  operationId: inviteTeamMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{team_id}/list_pending_invites\n  method: get\n  operationId: listPendingTeamInvites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{team_id}/cancel_team_member_invite\n  method: post\n  operationId: cancelTeamMemberInvite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{team_id}/update_team_member_role\n  method: post\n  operationId: updateTeamMemberRole\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/convex/agentic-access/convex-agentic-access.yml
summary_line: 55 operations · 32 acting
tags:
- Backend
- Database
- Functions
- Real-Time
- Reactive
- Serverless
- TypeScript
---
