---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 12
api_specs:
- filename: amazon-mq-broker-engine-types-api-openapi.yml
  format: yaml
  label: Amazon MQ Broker Engine Types API
  slug: amazon-mq-broker-engine-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mq/openapi/amazon-mq-broker-engine-types-api-openapi.yml
- filename: amazon-mq-broker-instance-options-api-openapi.yml
  format: yaml
  label: Amazon MQ Broker Instance Options API
  slug: amazon-mq-broker-instance-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mq/openapi/amazon-mq-broker-instance-options-api-openapi.yml
- filename: amazon-mq-brokers-api-openapi.yml
  format: yaml
  label: Amazon MQ Brokers API
  slug: amazon-mq-brokers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mq/openapi/amazon-mq-brokers-api-openapi.yml
- filename: amazon-mq-configurations-api-openapi.yml
  format: yaml
  label: Amazon MQ Configurations API
  slug: amazon-mq-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mq/openapi/amazon-mq-configurations-api-openapi.yml
- filename: amazon-mq-tags-api-openapi.yml
  format: yaml
  label: Amazon MQ Tags API
  slug: amazon-mq-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mq/openapi/amazon-mq-tags-api-openapi.yml
- filename: amazon-mq-operations-api-openapi.yml
  format: yaml
  label: Amazon MQ Mq Operations API
  slug: amazon-mq-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mq/openapi/amazon-mq-operations-api-openapi.yml
- filename: amazon-mq-users-api-openapi.yml
  format: yaml
  label: Amazon MQ Mq Users API
  slug: amazon-mq-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mq/openapi/amazon-mq-users-api-openapi.yml
consequence_counts:
  read: 12
  safety-critical: 1
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon MQ Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/brokers/{BrokerId}/reboot
operation_count: 25
overview: 'Amazon MQ exposes 25 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read, 12 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon MQ
provider_slug: amazon-mq
slug: amazon-mq-agentic-access
source_filename: amazon-mq-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-mq-broker-engine-types-api-openapi.yml, openapi/amazon-mq-broker-instance-options-api-openapi.yml,\n  openapi/amazon-mq-brokers-api-openapi.yml, openapi/amazon-mq-configurations-api-openapi.yml,\n  openapi/amazon-mq-operations-api-openapi.yml, openapi/amazon-mq-tags-api-openapi.yml, openapi/amazon-mq-users-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 25\n  by_action_class:\n    connected: 12\n    acting: 13\n  by_consequence:\n    read: 12\n    write: 12\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/broker-engine-types\n  method: get\n  operationId: DescribeBrokerEngineTypes\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/broker-instance-options\n  method: get\n  operationId: DescribeBrokerInstanceOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/brokers\n  method: post\n  operationId: CreateBroker\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/brokers\n  method: get\n  operationId: ListBrokers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/brokers/{BrokerId}\n  method: delete\n  operationId: DeleteBroker\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/brokers/{BrokerId}\n  method: get\n  operationId: DescribeBroker\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/brokers/{BrokerId}\n  method: put\n  operationId: UpdateBroker\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/configurations\n  method: post\n  operationId: CreateConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/configurations\n  method: get\n  operationId: ListConfigurations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/configurations/{ConfigurationId}\n  method: delete\n  operationId: DeleteConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/configurations/{ConfigurationId}\n  method: get\n  operationId: DescribeConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/configurations/{ConfigurationId}\n  method: put\n  operationId: UpdateConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/configurations/{ConfigurationId}/revisions/{ConfigurationRevision}\n  method: get\n  operationId: DescribeConfigurationRevision\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/configurations/{ConfigurationId}/revisions\n  method: get\n  operationId: ListConfigurationRevisions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/brokers/{BrokerId}/shared-resources\n  method: get\n\
  \  operationId: DescribeSharedResources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/brokers/{BrokerId}/promote\n  method: post\n  operationId: Promote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/brokers/{BrokerId}/reboot\n  method: post\n  operationId: RebootBroker\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/tags/{ResourceArn}\n  method: post\n  operationId:\
  \ CreateTags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tags/{ResourceArn}\n  method: delete\n  operationId: DeleteTags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tags/{ResourceArn}\n  method: get\n  operationId: ListTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/brokers/{BrokerId}/users/{Username}\n  method: post\n  operationId: CreateUser\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/brokers/{BrokerId}/users/{Username}\n  method: delete\n  operationId: DeleteUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/brokers/{BrokerId}/users/{Username}\n  method: get\n  operationId: DescribeUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/brokers/{BrokerId}/users/{Username}\n  method: put\n  operationId: UpdateUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/brokers/{BrokerId}/users\n  method: get\n  operationId: ListUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/amazon-mq/agentic-access/amazon-mq-agentic-access.yml
summary_line: 25 operations · 13 acting · 1 human-in-the-loop
tags:
- Amazon Web Services
- Message Queue
- Messaging
- Message Broker
- RabbitMQ
---
