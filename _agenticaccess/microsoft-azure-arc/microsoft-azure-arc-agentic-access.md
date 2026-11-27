---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 4
api_specs:
- filename: microsoft-azure-arc-machines-api-openapi.yml
  format: yaml
  label: Azure Arc Machines API
  slug: microsoft-azure-arc-machines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-arc/openapi/microsoft-azure-arc-machines-api-openapi.yml
- filename: microsoft-azure-arc-connectedclusters-api-openapi.yml
  format: yaml
  label: Azure Arc Connected Clusters API
  slug: microsoft-azure-arc-connectedclusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-arc/openapi/microsoft-azure-arc-connectedclusters-api-openapi.yml
- filename: microsoft-azure-arc-extensions-api-openapi.yml
  format: yaml
  label: Azure Arc Extensions API
  slug: microsoft-azure-arc-extensions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-arc/openapi/microsoft-azure-arc-extensions-api-openapi.yml
- filename: microsoft-azure-arc-gateways-api-openapi.yml
  format: yaml
  label: Azure Arc Gateways API
  slug: microsoft-azure-arc-gateways-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-arc/openapi/microsoft-azure-arc-gateways-api-openapi.yml
- filename: microsoft-azure-arc-licenseprofiles-api-openapi.yml
  format: yaml
  label: Azure Arc License Profiles API
  slug: microsoft-azure-arc-licenseprofiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-arc/openapi/microsoft-azure-arc-licenseprofiles-api-openapi.yml
- filename: microsoft-azure-arc-licenses-api-openapi.yml
  format: yaml
  label: Azure Arc Licenses API
  slug: microsoft-azure-arc-licenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-arc/openapi/microsoft-azure-arc-licenses-api-openapi.yml
- filename: microsoft-azure-arc-machineextensions-api-openapi.yml
  format: yaml
  label: Azure Arc Machine Extensions API
  slug: microsoft-azure-arc-machineextensions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-arc/openapi/microsoft-azure-arc-machineextensions-api-openapi.yml
- filename: microsoft-azure-arc-machineextensions-setup-api-openapi.yml
  format: yaml
  label: Azure Arc MachineExtensions Setup API
  slug: microsoft-azure-arc-machineextensions-setup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-arc/openapi/microsoft-azure-arc-machineextensions-setup-api-openapi.yml
- filename: microsoft-azure-arc-machineextensions-upgrade-api-openapi.yml
  format: yaml
  label: Azure Arc MachineExtensions Upgrade API
  slug: microsoft-azure-arc-machineextensions-upgrade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-arc/openapi/microsoft-azure-arc-machineextensions-upgrade-api-openapi.yml
- filename: microsoft-azure-arc-machinenetworkprofile-api-openapi.yml
  format: yaml
  label: Azure Arc Machine Network Profile API
  slug: microsoft-azure-arc-machinenetworkprofile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-arc/openapi/microsoft-azure-arc-machinenetworkprofile-api-openapi.yml
- filename: microsoft-azure-arc-machineruncommands-api-openapi.yml
  format: yaml
  label: Azure Arc Machine Run Commands API
  slug: microsoft-azure-arc-machineruncommands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-arc/openapi/microsoft-azure-arc-machineruncommands-api-openapi.yml
- filename: microsoft-azure-arc-networksecurityperimeterconfiguration-api-openapi.yml
  format: yaml
  label: Azure Arc Network Security Perimeter Configuration API
  slug: microsoft-azure-arc-networksecurityperimeterconfiguration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-arc/openapi/microsoft-azure-arc-networksecurityperimeterconfiguration-api-openapi.yml
- filename: microsoft-azure-arc-privatelinkresources-api-openapi.yml
  format: yaml
  label: Azure Arc Private Link Resources API
  slug: microsoft-azure-arc-privatelinkresources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-arc/openapi/microsoft-azure-arc-privatelinkresources-api-openapi.yml
- filename: microsoft-azure-arc-settings-api-openapi.yml
  format: yaml
  label: Azure Arc Settings API
  slug: microsoft-azure-arc-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-arc/openapi/microsoft-azure-arc-settings-api-openapi.yml
- filename: microsoft-azure-arc-subscriptions-api-openapi.yml
  format: yaml
  label: Azure Arc Subscriptions API
  slug: microsoft-azure-arc-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-arc/openapi/microsoft-azure-arc-subscriptions-api-openapi.yml
- filename: microsoft-azure-arc-vmapplications-api-openapi.yml
  format: yaml
  label: Azure Arc Vm Applications API
  slug: microsoft-azure-arc-vmapplications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-arc/openapi/microsoft-azure-arc-vmapplications-api-openapi.yml
- filename: microsoft-azure-arc-operations-api-openapi.yml
  format: yaml
  label: Azure Arc Operations API
  slug: microsoft-azure-arc-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-arc/openapi/microsoft-azure-arc-operations-api-openapi.yml
- filename: microsoft-azure-arc-private-endpoint-connections-api-openapi.yml
  format: yaml
  label: Azure Arc Private Endpoint Connections API
  slug: microsoft-azure-arc-private-endpoint-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-arc/openapi/microsoft-azure-arc-private-endpoint-connections-api-openapi.yml
consequence_counts:
  read: 4
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Azure Arc Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Azure Arc exposes 7 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Azure Arc
provider_slug: microsoft-azure-arc
slug: microsoft-azure-arc-agentic-access
source_filename: microsoft-azure-arc-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/microsoft-azure-arc-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 4\n    acting: 3\n  by_consequence:\n    read: 4\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /providers/Microsoft.HybridCompute/operations\n  method: get\n  operationId: listOperations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/providers/Microsoft.HybridCompute/machines\n  method: get\n  operationId: listMachinesBySubscription\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.HybridCompute/machines\n  method: get\n  operationId: listMachinesByResourceGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.HybridCompute/machines/{name}\n  method: get\n  operationId: getMachines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.HybridCompute/machines/{name}\n  method: put\n\
  \  operationId: createOrUpdateMachines\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.HybridCompute/machines/{name}\n  method: patch\n  operationId: updateMachines\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.HybridCompute/machines/{name}\n  method: delete\n  operationId:\
  \ deleteMachines\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n"
source_yaml_url: https://artifacts.apis.io/microsoft-azure-arc/agentic-access/microsoft-azure-arc-agentic-access.yml
summary_line: 7 operations · 3 acting
tags:
- Arc
- Hybrid Cloud
- Kubernetes
- Multi-Cloud
- Server Management
---
