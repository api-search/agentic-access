---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 19
api_specs:
- filename: amazon-resource-explorer-index-api-openapi.yml
  format: yaml
  label: Amazon Resource Explorer Index API
  slug: amazon-resource-explorer-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-resource-explorer/openapi/amazon-resource-explorer-index-api-openapi.yml
- filename: amazon-resource-explorer-resources-api-openapi.yml
  format: yaml
  label: Amazon Resource Explorer Resources API
  slug: amazon-resource-explorer-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-resource-explorer/openapi/amazon-resource-explorer-resources-api-openapi.yml
- filename: amazon-resource-explorer-search-api-openapi.yml
  format: yaml
  label: Amazon Resource Explorer Search API
  slug: amazon-resource-explorer-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-resource-explorer/openapi/amazon-resource-explorer-search-api-openapi.yml
- filename: amazon-resource-explorer-tags-api-openapi.yml
  format: yaml
  label: Amazon Resource Explorer Tags API
  slug: amazon-resource-explorer-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-resource-explorer/openapi/amazon-resource-explorer-tags-api-openapi.yml
- filename: amazon-resource-explorer-views-api-openapi.yml
  format: yaml
  label: Amazon Resource Explorer Views API
  slug: amazon-resource-explorer-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-resource-explorer/openapi/amazon-resource-explorer-views-api-openapi.yml
- filename: amazon-resource-explorer-operations-api-openapi.yml
  format: yaml
  label: Amazon Resource Explorer Resource Explorer Operations API
  slug: amazon-resource-explorer-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-resource-explorer/openapi/amazon-resource-explorer-operations-api-openapi.yml
consequence_counts:
  read: 19
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon Resource Explorer Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 32
overview: 'Amazon Resource Explorer exposes 32 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read and 13 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon Resource Explorer
provider_slug: amazon-resource-explorer
slug: amazon-resource-explorer-agentic-access
source_filename: amazon-resource-explorer-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-resource-explorer-index-api-openapi.yml, openapi/amazon-resource-explorer-operations-api-openapi.yml,\n  openapi/amazon-resource-explorer-resources-api-openapi.yml, openapi/amazon-resource-explorer-search-api-openapi.yml,\n  openapi/amazon-resource-explorer-tags-api-openapi.yml, openapi/amazon-resource-explorer-views-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 32\n  by_action_class:\n    connected: 19\n    acting: 13\n  by_consequence:\n    read: 19\n    write: 13\n  human_in_the_loop_required: 0\noperations:\n- path: /GetIndex\n  method: post\n  operationId: GetIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /CreateIndex\n  method: post\n  operationId: CreateIndex\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /DeleteIndex\n  method: post\n  operationId: DeleteIndex\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ListIndexes\n  method: post\n  operationId: ListIndexes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /CreateResourceExplorerSetup\n  method: post\n\
  \  operationId: CreateResourceExplorerSetup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /DeleteResourceExplorerSetup\n  method: post\n  operationId: DeleteResourceExplorerSetup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /DisassociateDefaultView\n  method: post\n  operationId: DisassociateDefaultView\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /GetAccountLevelServiceConfiguration\n  method: post\n  operationId: GetAccountLevelServiceConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /GetDefaultView\n  method: post\n  operationId: GetDefaultView\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /GetManagedView\n  method: post\n  operationId: GetManagedView\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /GetResourceExplorerSetup\n  method: post\n  operationId: GetResourceExplorerSetup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /GetServiceIndex\n  method: post\n  operationId: GetServiceIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /GetServiceView\n  method: post\n  operationId: GetServiceView\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ListIndexesForMembers\n  method: post\n  operationId: ListIndexesForMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ListManagedViews\n  method: post\n  operationId: ListManagedViews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ListResources\n  method: post\n  operationId: ListResources\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ListServiceIndexes\n  method: post\n  operationId: ListServiceIndexes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ListServiceViews\n  method: post\n  operationId: ListServiceViews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ListStreamingAccessForServices\n  method: post\n  operationId: ListStreamingAccessForServices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /UpdateIndexType\n  method: post\n  operationId: UpdateIndexType\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n    \
  \  max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /UpdateView\n  method: post\n  operationId: UpdateView\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /AssociateDefaultView\n  method: post\n  operationId: AssociateDefaultView\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ListSupportedResourceTypes\n  method: post\n  operationId: ListSupportedResourceTypes\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Search\n  method: post\n  operationId: Search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags/{resourceArn}\n  method: get\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags/{resourceArn}\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/{resourceArn}\n  method: delete\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /BatchGetView\n  method: post\n  operationId: BatchGetView\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /CreateView\n  method: post\n  operationId: CreateView\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /GetView\n  method: post\n  operationId: GetView\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /DeleteView\n  method: post\n  operationId: DeleteView\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ListViews\n  method: post\n  operationId: ListViews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/amazon-resource-explorer/agentic-access/amazon-resource-explorer-agentic-access.yml
summary_line: 32 operations · 13 acting
tags:
- Amazon Web Services
- Discovery
- Inventory
- Resource Management
---
