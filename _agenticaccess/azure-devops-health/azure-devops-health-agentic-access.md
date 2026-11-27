---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 21
api_specs:
- filename: azure-devops-health-availabilitystatuses-api-openapi.yml
  format: yaml
  label: Azure DevOps Health Availability Statuses API
  slug: azure-devops-health-availabilitystatuses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-devops-health/openapi/azure-devops-health-availabilitystatuses-api-openapi.yml
- filename: azure-devops-health-childavailabilitystatuses-api-openapi.yml
  format: yaml
  label: Azure DevOps Health Child Availability Statuses API
  slug: azure-devops-health-childavailabilitystatuses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-devops-health/openapi/azure-devops-health-childavailabilitystatuses-api-openapi.yml
- filename: azure-devops-health-childresources-api-openapi.yml
  format: yaml
  label: Azure DevOps Health Child Resources API
  slug: azure-devops-health-childresources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-devops-health/openapi/azure-devops-health-childresources-api-openapi.yml
- filename: azure-devops-health-emergingissues-api-openapi.yml
  format: yaml
  label: Azure DevOps Health Emerging Issues API
  slug: azure-devops-health-emergingissues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-devops-health/openapi/azure-devops-health-emergingissues-api-openapi.yml
- filename: azure-devops-health-event-api-openapi.yml
  format: yaml
  label: Azure DevOps Health Event API
  slug: azure-devops-health-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-devops-health/openapi/azure-devops-health-event-api-openapi.yml
- filename: azure-devops-health-eventimpactedresources-api-openapi.yml
  format: yaml
  label: Azure DevOps Health Event Impacted Resources API
  slug: azure-devops-health-eventimpactedresources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-devops-health/openapi/azure-devops-health-eventimpactedresources-api-openapi.yml
- filename: azure-devops-health-events-api-openapi.yml
  format: yaml
  label: Azure DevOps Health Events API
  slug: azure-devops-health-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-devops-health/openapi/azure-devops-health-events-api-openapi.yml
- filename: azure-devops-health-metadata-api-openapi.yml
  format: yaml
  label: Azure DevOps Health Metadata API
  slug: azure-devops-health-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-devops-health/openapi/azure-devops-health-metadata-api-openapi.yml
- filename: azure-devops-health-operations-api-openapi.yml
  format: yaml
  label: Azure DevOps Health Operations API
  slug: azure-devops-health-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-devops-health/openapi/azure-devops-health-operations-api-openapi.yml
- filename: azure-devops-health-securityadvisoryimpactedresources-api-openapi.yml
  format: yaml
  label: Azure DevOps Health Security Advisory Impacted Resources API
  slug: azure-devops-health-securityadvisoryimpactedresources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-devops-health/openapi/azure-devops-health-securityadvisoryimpactedresources-api-openapi.yml
consequence_counts:
  read: 21
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Azure Resource Health Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 26
overview: 'Azure Resource Health exposes 26 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Azure Resource Health
provider_slug: azure-devops-health
slug: azure-devops-health-agentic-access
source_filename: azure-devops-health-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/azure-devops-health-availabilitystatuses-api-openapi.yml, openapi/azure-devops-health-childavailabilitystatuses-api-openapi.yml,\n  openapi/azure-devops-health-childresources-api-openapi.yml, openapi/azure-devops-health-emergingissues-api-openapi.yml,\n  openapi/azure-devops-health-event-api-openapi.yml, openapi/azure-devops-health-eventimpactedresources-api-openapi.yml,\n  openapi/azure-devops-health-events-api-openapi.yml, openapi/azure-devops-health-metadata-api-openapi.yml,\n  openapi/azure-devops-health-operations-api-openapi.yml, openapi/azure-devops-health-securityadvisoryimpactedresources-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n\
  \    connected: 21\n    acting: 5\n  by_consequence:\n    read: 21\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /{resourceUri}/providers/Microsoft.ResourceHealth/availabilityStatuses\n  method: get\n  operationId: AvailabilityStatuses_List\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /{resourceUri}/providers/Microsoft.ResourceHealth/availabilityStatuses/current\n  method: get\n  operationId: AvailabilityStatuses_GetByResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/providers/Microsoft.ResourceHealth/availabilityStatuses\n  method: get\n  operationId: AvailabilityStatuses_ListBySubscriptionId\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.ResourceHealth/availabilityStatuses\n  method: get\n  operationId: AvailabilityStatuses_ListByResourceGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /{resourceUri}/providers/Microsoft.ResourceHealth/childAvailabilityStatuses\n  method: get\n  operationId: ChildAvailabilityStatuses_List\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /{resourceUri}/providers/Microsoft.ResourceHealth/childAvailabilityStatuses/current\n  method: get\n  operationId: ChildAvailabilityStatuses_GetByResource\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /{resourceUri}/providers/Microsoft.ResourceHealth/childResources\n  method: get\n  operationId: ChildResources_List\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /providers/Microsoft.ResourceHealth/emergingIssues\n  method: get\n  operationId: EmergingIssues_List\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /providers/Microsoft.ResourceHealth/emergingIssues/{issueName}\n  method: get\n  operationId: EmergingIssues_Get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /providers/Microsoft.ResourceHealth/events/{eventTrackingId}\n  method: get\n  operationId: Event_GetByTenantIdAndTrackingId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /providers/Microsoft.ResourceHealth/events/{eventTrackingId}/fetchEventDetails\n  method: post\n  operationId: Event_fetchDetailsByTenantIdAndTrackingId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/providers/Microsoft.ResourceHealth/events/{eventTrackingId}\n  method: get\n\
  \  operationId: Event_GetBySubscriptionIdAndTrackingId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/providers/Microsoft.ResourceHealth/events/{eventTrackingId}/fetchBillingCommunicationDetails\n  method: post\n  operationId: Event_fetchBilllingCommunicationDetailsBySubscriptionIdAndTrackingId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/providers/Microsoft.ResourceHealth/events/{eventTrackingId}/fetchEventDetails\n  method: post\n  operationId: Event_fetchDetailsBySubscriptionIdAndTrackingId\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n- path: /providers/Microsoft.ResourceHealth/events/{eventTrackingId}/impactedResources\n  method: get\n  operationId: ImpactedResources_ListByTenantIdAndEventId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /providers/Microsoft.ResourceHealth/events/{eventTrackingId}/impactedResources/{impactedResourceName}\n  method: get\n  operationId: ImpactedResources_GetByTenantId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n\
  - path: /subscriptions/{subscriptionId}/providers/Microsoft.ResourceHealth/events/{eventTrackingId}/impactedResources\n  method: get\n  operationId: ImpactedResources_ListBySubscriptionIdAndEventId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/providers/Microsoft.ResourceHealth/events/{eventTrackingId}/impactedResources/{impactedResourceName}\n  method: get\n  operationId: ImpactedResources_Get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /{resourceUri}/providers/Microsoft.ResourceHealth/events\n  method: get\n  operationId: Events_ListBySingleResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /providers/Microsoft.ResourceHealth/events\n  method: get\n  operationId: Events_ListByTenantId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/providers/Microsoft.ResourceHealth/events\n  method: get\n  operationId: Events_ListBySubscriptionId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /providers/Microsoft.ResourceHealth/metadata\n  method: get\n  operationId: Metadata_List\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /providers/Microsoft.ResourceHealth/metadata/{name}\n\
  \  method: get\n  operationId: Metadata_GetEntity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /providers/Microsoft.ResourceHealth/operations\n  method: get\n  operationId: Operations_List\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /providers/Microsoft.ResourceHealth/events/{eventTrackingId}/listSecurityAdvisoryImpactedResources\n  method: post\n  operationId: SecurityAdvisoryImpactedResources_ListByTenantIdAndEventId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n \
  \   scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/providers/Microsoft.ResourceHealth/events/{eventTrackingId}/listSecurityAdvisoryImpactedResources\n  method: post\n  operationId: SecurityAdvisoryImpactedResources_ListBySubscriptionIdAndEventId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n"
source_yaml_url: https://artifacts.apis.io/azure-devops-health/agentic-access/azure-devops-health-agentic-access.yml
summary_line: 26 operations · 5 acting
tags:
- Continuous Integration
- Developer Tools
- Public APIs
- Microsoft Azure
- Microsoft
- Monitoring
- Service Health
---
