---
acting_count: 261
action_class_counts:
  acting: 261
  connected: 213
api_specs:
- filename: apigee-hybrid-api-openapi.yml
  format: yaml
  label: Apigee Hybrid API
  slug: apigee-hybrid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apigee/openapi/apigee-hybrid-api-openapi.yml
- filename: apigee-organizations-api-openapi.yml
  format: yaml
  label: Apigee Organizations API
  slug: apigee-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apigee/openapi/apigee-organizations-api-openapi.yml
- filename: apigee-projects-api-openapi.yml
  format: yaml
  label: Apigee Projects API
  slug: apigee-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apigee/openapi/apigee-projects-api-openapi.yml
consequence_counts:
  physical: 18
  read: 213
  safety-critical: 7
  write: 236
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 7
kind: agentic-access
layout: agentic-access
method: generated
name: Apigee Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /v1/organizations/{organizationsId}/controlPlaneAccess
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/organizations/{organizationsId}/environments/{environmentsId}/securityActions/{securityActionsId}:disable
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/organizations/{organizationsId}/environments/{environmentsId}/traceConfig/overrides
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/organizations/{organizationsId}/environments/{environmentsId}/traceConfig/overrides/{overridesId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /v1/organizations/{organizationsId}/environments/{environmentsId}/traceConfig/overrides/{overridesId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/projects/{projectsId}/locations/{locationsId}/plugins/{pluginsId}/instances/{instancesId}:disableAction
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/projects/{projectsId}/locations/{locationsId}/plugins/{pluginsId}:disable
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/organizations/{organizationsId}/environments/{environmentsId}/apis/{apisId}/revisions/{revisionsId}/deployments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/organizations/{organizationsId}/environments/{environmentsId}/apis/{apisId}/revisions/{revisionsId}/deployments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/organizations/{organizationsId}/environments/{environmentsId}/apis/{apisId}/revisions/{revisionsId}/deployments:generateDeployChangeReport
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/organizations/{organizationsId}/environments/{environmentsId}/apis/{apisId}/revisions/{revisionsId}/deployments:generateUndeployChangeReport
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/organizations/{organizationsId}/environments/{environmentsId}/archiveDeployments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v1/organizations/{organizationsId}/environments/{environmentsId}/archiveDeployments/{archiveDeploymentsId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/organizations/{organizationsId}/environments/{environmentsId}/archiveDeployments/{archiveDeploymentsId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/organizations/{organizationsId}/environments/{environmentsId}/archiveDeployments/{archiveDeploymentsId}:generateDownloadUrl
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/organizations/{organizationsId}/environments/{environmentsId}/archiveDeployments:generateUploadUrl
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/organizations/{organizationsId}/environments/{environmentsId}/deployments/{deploymentsId}:setIamPolicy
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/organizations/{organizationsId}/environments/{environmentsId}/deployments/{deploymentsId}:testIamPermissions
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/organizations/{organizationsId}/environments/{environmentsId}/sharedflows/{sharedflowsId}/revisions/{revisionsId}/deployments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/organizations/{organizationsId}/environments/{environmentsId}/sharedflows/{sharedflowsId}/revisions/{revisionsId}/deployments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/projects/{projectsId}/locations/{locationsId}/deployments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v1/projects/{projectsId}/locations/{locationsId}/deployments/{deploymentsId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/projects/{projectsId}/locations/{locationsId}/deployments/{deploymentsId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/projects/{projectsId}/locations/{locationsId}/servers:configureAndDeployServer
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/projects/{projectsId}:provisionOrganization
operation_count: 474
overview: 'Apigee exposes 474 API operations that an AI agent could call, of which 261 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 213 read, 236 write, 18 physical, and 7 safety-critical.


  7 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Apigee
provider_slug: apigee
slug: apigee-agentic-access
source_filename: apigee-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/apigee-hybrid-api-openapi.yml, openapi/apigee-organizations-api-openapi.yml,\n  openapi/apigee-projects-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 474\n  by_action_class:\n    connected: 213\n    acting: 261\n  by_consequence:\n    read: 213\n    write: 236\n    safety-critical: 7\n    physical: 18\n  human_in_the_loop_required: 7\noperations:\n- path: /v1/hybrid/issuers\n  method: get\n  operationId: apigee.hybrid.issuers.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationsId}\n\
  \  method: delete\n  operationId: apigee.organizations.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationsId}\n  method: put\n  operationId: apigee.organizations.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationsId}\n  method: get\n  operationId: apigee.organizations.get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationsId}:setSyncAuthorization\n  method: post\n  operationId: apigee.organizations.setSyncAuthorization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationsId}:getSyncAuthorization\n  method: post\n  operationId: apigee.organizations.getSyncAuthorization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /v1/organizations/{organizationsId}/controlPlaneAccess\n  method: patch\n  operationId: apigee.organizations.updateControlPlaneAccess\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/organizations/{organizationsId}/controlPlaneAccess\n  method: get\n  operationId: apigee.organizations.getControlPlaneAccess\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationsId}/mcpServerConfig\n  method: get\n  operationId: apigee.organizations.getMcpServerConfig\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationsId}/deployedIngressConfig\n  method: get\n  operationId: apigee.organizations.getDeployedIngressConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationsId}/securitySettings\n  method: get\n  operationId: apigee.organizations.getSecuritySettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationsId}/securitySettings\n  method: patch\n  operationId:\
  \ apigee.organizations.updateSecuritySettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations\n  method: get\n  operationId: apigee.organizations.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations\n  method: post\n  operationId: apigee.organizations.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationsId}:setAddons\n  method: post\n  operationId: apigee.organizations.setAddons\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationsId}/runtimeConfig\n  method: get\n  operationId: apigee.organizations.getRuntimeConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationsId}:getProjectMapping\n  method: get\n  operationId:\
  \ apigee.organizations.getProjectMapping\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationsId}/instances/{instancesId}\n  method: patch\n  operationId: apigee.organizations.instances.patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationsId}/instances/{instancesId}\n  method: delete\n  operationId: apigee.organizations.instances.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationsId}/instances/{instancesId}\n  method: get\n  operationId: apigee.organizations.instances.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationsId}/instances\n  method: post\n  operationId: apigee.organizations.instances.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/organizations/{organizationsId}/instances\n  method: get\n  operationId: apigee.organizations.instances.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationsId}/instances/{instancesId}:reportStatus\n  method: post\n  operationId: apigee.organizations.instances.reportStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationsId}/instances/{instancesId}/canaryevaluations\n  method: post\n  operationId: apigee.organizations.instances.canaryevaluations.create\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationsId}/instances/{instancesId}/canaryevaluations/{canaryevaluationsId}\n  method: get\n  operationId: apigee.organizations.instances.canaryevaluations.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationsId}/instances/{instancesId}/natAddresses\n  method: get\n  operationId: apigee.organizations.instances.natAddresses.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationsId}/instances/{instancesId}/natAddresses\n  method: post\n  operationId: apigee.organizations.instances.natAddresses.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationsId}/instances/{instancesId}/natAddresses/{natAddressesId}\n  method: delete\n  operationId: apigee.organizations.instances.natAddresses.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationsId}/instances/{instancesId}/natAddresses/{natAddressesId}\n  method: get\n  operationId: apigee.organizations.instances.natAddresses.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationsId}/instances/{instancesId}/natAddresses/{natAddressesId}:activate\n  method: post\n  operationId: apigee.organizations.instances.natAddresses.activate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationsId}/instances/{instancesId}/attachments\n  method: post\n  operationId: apigee.organizations.instances.attachments.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationsId}/instances/{instancesId}/attachments\n  method: get\n  operationId: apigee.organizations.instances.attachments.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationsId}/instances/{instancesId}/attachments/{attachmentsId}\n\
  \  method: get\n  operationId: apigee.organizations.instances.attachments.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationsId}/instances/{instancesId}/attachments/{attachmentsId}\n  method: delete\n  operationId: apigee.organizations.instances.attachments.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationsId}/sharedflows\n  method: get\n  operationId: apigee.organizations.sharedflows.list\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationsId}/sharedflows\n  method: post\n  operationId: apigee.organizations.sharedflows.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationsId}/sharedflows/{sharedflowsId}\n  method: delete\n  operationId: apigee.organizations.sharedflows.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationsId}/sharedflows/{sharedflowsId}\n  method: get\n  operationId: apigee.organizations.sharedflows.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationsId}/sharedflows/{sharedflowsId}:move\n  method: post\n  operationId: apigee.organizations.sharedflows.move\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationsId}/sharedflows/{sharedflowsId}/deployments\n\
  \  method: get\n  operationId: apigee.organizations.sharedflows.deployments.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationsId}/sharedflows/{sharedflowsId}/revisions/{revisionsId}\n  method: post\n  operationId: apigee.organizations.sharedflows.revisions.updateSharedFlowRevision\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationsId}/sharedflows/{sharedflowsId}/revisions/{revisionsId}\n  method: delete\n  operationId: apigee.organizations.sharedflows.revisions.delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationsId}/sharedflows/{sharedflowsId}/revisions/{revisionsId}\n  method: get\n  operationId: apigee.organizations.sharedflows.revisions.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationsId}/sharedflows/{sharedflowsId}/revisions/{revisionsId}/deployments\n  method: get\n  operationId: apigee.organizations.sharedflows.revisions.deployments.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationsId}/deployments\n  method: get\n  operationId: apigee.organizations.deployments.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationsId}/securityAssessmentResults:batchCompute\n  method: post\n  operationId: apigee.organizations.securityAssessmentResults.batchCompute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/organizations/{organizationsId}/apimServiceExtensions\n  method: get\n  operationId: apigee.organizations.apimServiceExtensions.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationsId}/apimServiceExtensions\n  method: post\n  operationId: apigee.organizations.apimServiceExtensions.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationsId}/apimServiceExtensions/{apimServiceExtensionsId}\n  method: delete\n  operationId: apigee.organizations.apimServiceExtensions.delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationsId}/apimServiceExtensions/{apimServiceExtensionsId}\n  method: patch\n  operationId: apigee.organizations.apimServiceExtensions.patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationsId}/apimServiceExtensions/{apimServiceExtensionsId}\n  method: get\n  operationId: apigee.organizations.apimServiceExtensions.get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationsId}/dnsZones/{dnsZonesId}\n  method: get\n  operationId: apigee.organizations.dnsZones.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationsId}/dnsZones/{dnsZonesId}\n  method: delete\n  operationId: apigee.organizations.dnsZones.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n  \
  \    - high-value\n    audit: required\n- path: /v1/organizations/{organizationsId}/dnsZones\n  method: post\n  operationId: apigee.organizations.dnsZones.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationsId}/dnsZones\n  method: get\n  operationId: apigee.organizations.dnsZones.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationsId}/securityProfiles\n  method: post\n  operationId: apigee.organizations.securityProfiles.create\n  x-agentic-access:\n \
  \   action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationsId}/securityProfiles\n  method: get\n  operationId: apigee.organizations.securityProfiles.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationsId}/securityProfiles/{securityProfilesId}\n  method: patch\n  operationId: apigee.organizations.securityProfiles.patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationsId}/securityProfiles/{securityProfilesId}\n  method: delete\n  operationId: apigee.organizations.securityProfiles.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationsId}/securityProfiles/{securityProfilesId}\n  method: get\n  operationId: apigee.organizations.securityProfiles.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationsId}/securityProfiles/{securityProfilesId}:listRevisions\n  method: get\n  operationId: apigee.organizations.securityProfiles.listRevisions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationsId}/securityProfiles/{securityProfilesId}/environments/{environmentsId}:computeEnvironmentScores\n  method: post\n  operationId: apigee.organizations.securityProfiles.environments.computeEnvironmentScores\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/organizations/{organizationsId}/securityProfiles/{securityProfilesId}/environments/{environmentsId}\n  method: delete\n  operationId: apigee.organizations.securityProfiles.environments.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationsId}/securityProfiles/{securityProfilesId}/environments\n  method: post\n  operationId: apigee.organizations.securityProfiles.environments.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationsId}/apis\n  method: get\n  operationId: apigee.organizations.apis.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationsId}/apis\n  method: post\n  operationId: apigee.organizations.apis.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationsId}/apis/{apisId}\n  method: get\n  operationId: apigee.organizations.apis.get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationsId}/apis/{apisId}\n  method: delete\n  operationId: apigee.organizations.apis.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationsId}/apis/{apisId}\n  method: patch\n  operationId: apigee.organizations.apis.patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n  \
  \  escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationsId}/apis/{apisId}:move\n  method: post\n  operationId: apigee.organizations.apis.move\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationsId}/apis/{apisId}/keyvaluemaps/{keyvaluemapsId}\n  method: put\n  operationId: apigee.organizations.apis.keyvaluemaps.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationsId}/apis/{apisId}/keyvaluemaps/{keyvaluemapsId}\n  method: get\n  operationId: apigee.organizations.apis.keyvaluemaps.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationsId}/apis/{apisId}/keyvaluemaps/{keyvaluemapsId}\n  method: delete\n  operationId: apigee.organizations.apis.keyvaluemaps.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n-\
  \ path: /v1/organizations/{organizationsId}/apis/{apisId}/keyvaluemaps\n  method: post\n  operationId: apigee.organizations.apis.keyvaluemaps.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationsId}/apis/{apisId}/keyvaluemaps/{keyvaluemapsId}/entries\n  method: post\n  operationId: apigee.organizations.apis.keyvaluemaps.entries.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n \
  \   audit: required\n- path: /v1/organizations/{organizationsId}/apis/{apisId}/keyvaluemaps/{keyvaluemapsId}/entries\n  method: get\n  operationId: apigee.organizations.apis.keyvaluemaps.entries.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (212 KB total) ---\n# Full source: https://artifacts.apis.io/apigee/agentic-access/apigee-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/apigee/agentic-access/apigee-agentic-access.yml
summary_line: 474 operations · 261 acting · 7 human-in-the-loop
tags:
- Apigee
- Advanced API Security
- AI Agents
- Analytics
- API Gateway
- API Governance
- API Hub
- API Management
- Developer Portal
- Enterprise
- Generative AI
- Hybrid
- Integration
- Microservices
- MCP
- Monetization
---
