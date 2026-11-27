---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 9
api_specs:
- filename: azure-container-registry-registries-api-openapi.yml
  format: yaml
  label: Azure Container Registry Registries API
  slug: azure-container-registry-registries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-container-registry/openapi/azure-container-registry-registries-api-openapi.yml
- filename: azure-container-registry-replications-api-openapi.yml
  format: yaml
  label: Azure Container Registry Replications API
  slug: azure-container-registry-replications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-container-registry/openapi/azure-container-registry-replications-api-openapi.yml
- filename: azure-container-registry-webhooks-api-openapi.yml
  format: yaml
  label: Azure Container Registry Webhooks API
  slug: azure-container-registry-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-container-registry/openapi/azure-container-registry-webhooks-api-openapi.yml
- filename: azure-container-registry-blobs-api-openapi.yml
  format: yaml
  label: Azure Container Registry Blobs API
  slug: microsoft-azure-container-registry-blobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-container-registry/openapi/azure-container-registry-blobs-api-openapi.yml
- filename: azure-container-registry-manifests-api-openapi.yml
  format: yaml
  label: Azure Container Registry Manifests API
  slug: microsoft-azure-container-registry-manifests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-container-registry/openapi/azure-container-registry-manifests-api-openapi.yml
- filename: azure-container-registry-acr-api-openapi.yml
  format: yaml
  label: Azure Container Registry Acr API
  slug: azure-container-registry-acr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-container-registry/openapi/azure-container-registry-acr-api-openapi.yml
- filename: azure-container-registry-azure-container-registry-api-openapi.yml
  format: yaml
  label: Azure Container Registry Azure Container Registry API
  slug: azure-container-registry-azure-container-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-container-registry/openapi/azure-container-registry-azure-container-registry-api-openapi.yml
- filename: azure-container-registry-cacherules-api-openapi.yml
  format: yaml
  label: Azure Container Registry Cache Rules API
  slug: azure-container-registry-cacherules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-container-registry/openapi/azure-container-registry-cacherules-api-openapi.yml
- filename: azure-container-registry-connectedregistries-api-openapi.yml
  format: yaml
  label: Azure Container Registry Connected Registries API
  slug: azure-container-registry-connectedregistries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-container-registry/openapi/azure-container-registry-connectedregistries-api-openapi.yml
- filename: azure-container-registry-credentialsets-api-openapi.yml
  format: yaml
  label: Azure Container Registry Credential Sets API
  slug: azure-container-registry-credentialsets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-container-registry/openapi/azure-container-registry-credentialsets-api-openapi.yml
- filename: azure-container-registry-oauth2-api-openapi.yml
  format: yaml
  label: Azure Container Registry Oauth2 API
  slug: azure-container-registry-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-container-registry/openapi/azure-container-registry-oauth2-api-openapi.yml
- filename: azure-container-registry-operations-api-openapi.yml
  format: yaml
  label: Azure Container Registry Operations API
  slug: azure-container-registry-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-container-registry/openapi/azure-container-registry-operations-api-openapi.yml
- filename: azure-container-registry-privatelinkresources-api-openapi.yml
  format: yaml
  label: Azure Container Registry Private Link Resources API
  slug: azure-container-registry-privatelinkresources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-container-registry/openapi/azure-container-registry-privatelinkresources-api-openapi.yml
- filename: azure-container-registry-runs-api-openapi.yml
  format: yaml
  label: Azure Container Registry Runs API
  slug: azure-container-registry-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-container-registry/openapi/azure-container-registry-runs-api-openapi.yml
- filename: azure-container-registry-scopemaps-api-openapi.yml
  format: yaml
  label: Azure Container Registry Scope Maps API
  slug: azure-container-registry-scopemaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-container-registry/openapi/azure-container-registry-scopemaps-api-openapi.yml
- filename: azure-container-registry-tasks-api-openapi.yml
  format: yaml
  label: Azure Container Registry Tasks API
  slug: azure-container-registry-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-container-registry/openapi/azure-container-registry-tasks-api-openapi.yml
- filename: azure-container-registry-tokens-api-openapi.yml
  format: yaml
  label: Azure Container Registry Tokens API
  slug: azure-container-registry-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-container-registry/openapi/azure-container-registry-tokens-api-openapi.yml
- filename: azure-container-registry-private-endpoint-connections-api-openapi.yml
  format: yaml
  label: Azure Container Registry Private Endpoint Connections API
  slug: azure-container-registry-private-endpoint-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-container-registry/openapi/azure-container-registry-private-endpoint-connections-api-openapi.yml
consequence_counts:
  read: 9
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Azure Container Registry Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 25
overview: 'Azure Container Registry exposes 25 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 16 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Azure Container Registry
provider_slug: azure-container-registry
slug: azure-container-registry-agentic-access
source_filename: azure-container-registry-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/azure-container-registry-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 25\n  by_action_class:\n    connected: 9\n    acting: 16\n  by_consequence:\n    read: 9\n    write: 16\n  human_in_the_loop_required: 0\noperations:\n- path: /providers/Microsoft.ContainerRegistry/operations\n  method: get\n  operationId: Operations_List\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/providers/Microsoft.ContainerRegistry/checkNameAvailability\n  method: post\n  operationId: Registries_CheckNameAvailability\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/providers/Microsoft.ContainerRegistry/registries\n  method: get\n  operationId: Registries_List\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.ContainerRegistry/registries\n  method: get\n  operationId: Registries_ListByResourceGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n\
  - path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.ContainerRegistry/registries/{registryName}\n  method: delete\n  operationId: Registries_Delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.ContainerRegistry/registries/{registryName}\n  method: get\n  operationId: Registries_Get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.ContainerRegistry/registries/{registryName}\n\
  \  method: patch\n  operationId: Registries_Update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.ContainerRegistry/registries/{registryName}\n  method: put\n  operationId: Registries_Create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.ContainerRegistry/registries/{registryName}/importImage\n\
  \  method: post\n  operationId: Registries_ImportImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.ContainerRegistry/registries/{registryName}/listCredentials\n  method: post\n  operationId: Registries_ListCredentials\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.ContainerRegistry/registries/{registryName}/listUsages\n\
  \  method: get\n  operationId: Registries_ListUsages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.ContainerRegistry/registries/{registryName}/regenerateCredential\n  method: post\n  operationId: Registries_RegenerateCredential\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.ContainerRegistry/registries/{registryName}/replications\n  method: get\n  operationId: Replications_List\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.ContainerRegistry/registries/{registryName}/replications/{replicationName}\n  method: delete\n  operationId: Replications_Delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.ContainerRegistry/registries/{registryName}/replications/{replicationName}\n  method: get\n  operationId: Replications_Get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n   \
  \ subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.ContainerRegistry/registries/{registryName}/replications/{replicationName}\n  method: patch\n  operationId: Replications_Update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.ContainerRegistry/registries/{registryName}/replications/{replicationName}\n  method: put\n  operationId: Replications_Create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n   \
  \   max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.ContainerRegistry/registries/{registryName}/webhooks\n  method: get\n  operationId: Webhooks_List\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.ContainerRegistry/registries/{registryName}/webhooks/{webhookName}\n  method: delete\n  operationId: Webhooks_Delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n   \
  \   - abnormal\n      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.ContainerRegistry/registries/{registryName}/webhooks/{webhookName}\n  method: get\n  operationId: Webhooks_Get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.ContainerRegistry/registries/{registryName}/webhooks/{webhookName}\n  method: patch\n  operationId: Webhooks_Update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n\
  - path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.ContainerRegistry/registries/{registryName}/webhooks/{webhookName}\n  method: put\n  operationId: Webhooks_Create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.ContainerRegistry/registries/{registryName}/webhooks/{webhookName}/getCallbackConfig\n  method: post\n  operationId: Webhooks_GetCallbackConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.ContainerRegistry/registries/{registryName}/webhooks/{webhookName}/listEvents\n  method: post\n  operationId: Webhooks_ListEvents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.ContainerRegistry/registries/{registryName}/webhooks/{webhookName}/ping\n  method: post\n  operationId: Webhooks_Ping\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n \
  \     human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n"
source_yaml_url: https://artifacts.apis.io/azure-container-registry/agentic-access/azure-container-registry-agentic-access.yml
summary_line: 25 operations · 16 acting
tags:
- Microsoft Azure
- Container Images
- Containers
- Docker
- Registry
---
