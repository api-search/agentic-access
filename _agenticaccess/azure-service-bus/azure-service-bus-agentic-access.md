---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 9
api_specs:
- filename: azure-service-bus-namespaces-api-openapi.yml
  format: yaml
  label: Azure Service Bus Namespaces API
  slug: azure-service-bus-namespaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-service-bus/openapi/azure-service-bus-namespaces-api-openapi.yml
- filename: azure-service-bus-queues-api-openapi.yml
  format: yaml
  label: Azure Service Bus Queues API
  slug: azure-service-bus-queues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-service-bus/openapi/azure-service-bus-queues-api-openapi.yml
- filename: azure-service-bus-subscriptions-api-openapi.yml
  format: yaml
  label: Azure Service Bus Subscriptions API
  slug: azure-service-bus-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-service-bus/openapi/azure-service-bus-subscriptions-api-openapi.yml
- filename: azure-service-bus-topics-api-openapi.yml
  format: yaml
  label: Azure Service Bus Topics API
  slug: azure-service-bus-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-service-bus/openapi/azure-service-bus-topics-api-openapi.yml
- filename: azure-service-bus-armdisasterrecoveries-api-openapi.yml
  format: yaml
  label: Azure Service Bus Arm Disaster Recoveries API
  slug: azure-service-bus-armdisasterrecoveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-service-bus/openapi/azure-service-bus-armdisasterrecoveries-api-openapi.yml
- filename: azure-service-bus-disasterrecoveryconfigs-api-openapi.yml
  format: yaml
  label: Azure Service Bus Disaster Recovery Configs API
  slug: azure-service-bus-disasterrecoveryconfigs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-service-bus/openapi/azure-service-bus-disasterrecoveryconfigs-api-openapi.yml
- filename: azure-service-bus-migrationconfigs-api-openapi.yml
  format: yaml
  label: Azure Service Bus Migration Configs API
  slug: azure-service-bus-migrationconfigs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-service-bus/openapi/azure-service-bus-migrationconfigs-api-openapi.yml
- filename: azure-service-bus-namespaces-authorizationrule-api-openapi.yml
  format: yaml
  label: Azure Service Bus Namespaces AuthorizationRule API
  slug: azure-service-bus-namespaces-authorizationrule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-service-bus/openapi/azure-service-bus-namespaces-authorizationrule-api-openapi.yml
- filename: azure-service-bus-networksecurityperimeterconfigurations-api-openapi.yml
  format: yaml
  label: Azure Service Bus Network Security Perimeter Configurations API
  slug: azure-service-bus-networksecurityperimeterconfigurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-service-bus/openapi/azure-service-bus-networksecurityperimeterconfigurations-api-openapi.yml
- filename: azure-service-bus-operations-api-openapi.yml
  format: yaml
  label: Azure Service Bus Operations API
  slug: azure-service-bus-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-service-bus/openapi/azure-service-bus-operations-api-openapi.yml
- filename: azure-service-bus-rules-api-openapi.yml
  format: yaml
  label: Azure Service Bus Rules API
  slug: azure-service-bus-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-service-bus/openapi/azure-service-bus-rules-api-openapi.yml
- filename: azure-service-bus-private-endpoint-connections-api-openapi.yml
  format: yaml
  label: Azure Service Bus Private Endpoint Connections API
  slug: azure-service-bus-private-endpoint-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-service-bus/openapi/azure-service-bus-private-endpoint-connections-api-openapi.yml
consequence_counts:
  read: 9
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Azure Service Bus Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 17
overview: 'Azure Service Bus exposes 17 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Azure Service Bus
provider_slug: azure-service-bus
slug: azure-service-bus-agentic-access
source_filename: azure-service-bus-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/azure-service-bus-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 9\n    acting: 8\n  by_consequence:\n    read: 9\n    write: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /subscriptions/{subscriptionId}/providers/Microsoft.ServiceBus/namespaces\n  method: get\n  operationId: Namespaces_List\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.ServiceBus/namespaces\n  method: get\n  operationId: Namespaces_ListByResourceGroup\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.ServiceBus/namespaces/{namespaceName}\n  method: get\n  operationId: Namespaces_Get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.ServiceBus/namespaces/{namespaceName}\n  method: put\n  operationId: Namespaces_CreateOrUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n   \
  \ audit: required\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.ServiceBus/namespaces/{namespaceName}\n  method: delete\n  operationId: Namespaces_Delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.ServiceBus/namespaces/{namespaceName}/queues\n  method: get\n  operationId: Queues_ListByNamespace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.ServiceBus/namespaces/{namespaceName}/queues/{queueName}\n\
  \  method: get\n  operationId: Queues_Get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.ServiceBus/namespaces/{namespaceName}/queues/{queueName}\n  method: put\n  operationId: Queues_CreateOrUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.ServiceBus/namespaces/{namespaceName}/queues/{queueName}\n  method: delete\n  operationId: Queues_Delete\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.ServiceBus/namespaces/{namespaceName}/topics\n  method: get\n  operationId: Topics_ListByNamespace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.ServiceBus/namespaces/{namespaceName}/topics/{topicName}\n  method: get\n  operationId: Topics_Get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n \
  \   - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.ServiceBus/namespaces/{namespaceName}/topics/{topicName}\n  method: put\n  operationId: Topics_CreateOrUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.ServiceBus/namespaces/{namespaceName}/topics/{topicName}\n  method: delete\n  operationId: Topics_Delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.ServiceBus/namespaces/{namespaceName}/topics/{topicName}/subscriptions\n  method: get\n  operationId: Subscriptions_ListByTopic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.ServiceBus/namespaces/{namespaceName}/topics/{topicName}/subscriptions/{subscriptionName}\n  method: get\n  operationId: Subscriptions_Get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.ServiceBus/namespaces/{namespaceName}/topics/{topicName}/subscriptions/{subscriptionName}\n\
  \  method: put\n  operationId: Subscriptions_CreateOrUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.ServiceBus/namespaces/{namespaceName}/topics/{topicName}/subscriptions/{subscriptionName}\n  method: delete\n  operationId: Subscriptions_Delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n"
source_yaml_url: https://artifacts.apis.io/azure-service-bus/agentic-access/azure-service-bus-agentic-access.yml
summary_line: 17 operations · 8 acting
tags:
- Microsoft Azure
- Cloud
- Enterprise
- Message Broker
- Messaging
- Pub/Sub
- Queues
- Real-Time
---
