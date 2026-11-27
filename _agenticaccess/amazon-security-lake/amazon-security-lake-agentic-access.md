---
acting_count: 24
action_class_counts:
  acting: 24
  connected: 11
api_specs:
- filename: amazon-security-lake-data-lakes-api-openapi.yml
  format: yaml
  label: Amazon Security Lake Data Lakes API
  slug: amazon-security-lake-data-lakes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-security-lake/openapi/amazon-security-lake-data-lakes-api-openapi.yml
- filename: amazon-security-lake-log-sources-api-openapi.yml
  format: yaml
  label: Amazon Security Lake Log Sources API
  slug: amazon-security-lake-log-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-security-lake/openapi/amazon-security-lake-log-sources-api-openapi.yml
- filename: amazon-security-lake-subscribers-api-openapi.yml
  format: yaml
  label: Amazon Security Lake Subscribers API
  slug: amazon-security-lake-subscribers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-security-lake/openapi/amazon-security-lake-subscribers-api-openapi.yml
- filename: amazon-security-lake-notification-api-openapi.yml
  format: yaml
  label: Amazon Security Lake Security Lake Notification API
  slug: amazon-security-lake-notification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-security-lake/openapi/amazon-security-lake-notification-api-openapi.yml
- filename: amazon-security-lake-tags-api-openapi.yml
  format: yaml
  label: Amazon Security Lake Security Lake Tags API
  slug: amazon-security-lake-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-security-lake/openapi/amazon-security-lake-tags-api-openapi.yml
consequence_counts:
  read: 11
  write: 24
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon Security Lake Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 35
overview: 'Amazon Security Lake exposes 35 API operations that an AI agent could call, of which 24 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 24 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon Security Lake
provider_slug: amazon-security-lake
slug: amazon-security-lake-agentic-access
source_filename: amazon-security-lake-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-security-lake-data-lakes-api-openapi.yml, openapi/amazon-security-lake-log-sources-api-openapi.yml,\n  openapi/amazon-security-lake-notification-api-openapi.yml, openapi/amazon-security-lake-subscribers-api-openapi.yml,\n  openapi/amazon-security-lake-tags-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 35\n  by_action_class:\n    acting: 24\n    connected: 11\n  by_consequence:\n    write: 24\n    read: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/datalake/exceptions/subscription\n  method: post\n  operationId: CreateDataLakeExceptionSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n \
  \   audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/datalake/exceptions/subscription\n  method: delete\n  operationId: DeleteDataLakeExceptionSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/datalake/exceptions/subscription\n  method: get\n  operationId: GetDataLakeExceptionSubscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datalake/exceptions/subscription\n  method: put\n  operationId: UpdateDataLakeExceptionSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/datalake/delegate\n  method: delete\n  operationId: DeregisterDataLakeDelegatedAdministrator\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/datalake/delegate\n  method: post\n  operationId: RegisterDataLakeDelegatedAdministrator\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/datalake/exceptions\n\
  \  method: post\n  operationId: ListDataLakeExceptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datalake/logsources/aws\n  method: post\n  operationId: CreateAwsLogSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/datalake/logsources/custom\n  method: post\n  operationId: CreateCustomLogSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/datalake\n  method: post\n  operationId: CreateDataLake\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/datalake\n  method: put\n  operationId: UpdateDataLake\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/datalake/organization/configuration\n  method: post\n  operationId: CreateDataLakeOrganizationConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/datalake/organization/configuration\n  method: get\n  operationId: GetDataLakeOrganizationConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datalake/logsources/aws/delete\n  method: post\n  operationId: DeleteAwsLogSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/datalake/logsources/custom/{sourceName}\n  method: delete\n  operationId: DeleteCustomLogSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/datalake/delete\n  method: post\n  operationId: DeleteDataLake\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/datalake/organization/configuration/delete\n  method: post\n  operationId: DeleteDataLakeOrganizationConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/datalake/sources\n  method: post\n  operationId: GetDataLakeSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/datalakes\n  method: get\n  operationId: ListDataLakes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datalake/logsources/list\n  method: post\n  operationId: ListLogSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datalake/logsources/aws\n  method: post\n  operationId: CreateAwsLogSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/datalake/logsources/custom\n  method: post\n  operationId: CreateCustomLogSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/datalake/sources\n  method: post\n  operationId: GetDataLakeSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datalake/logsources/list\n  method: post\n  operationId: ListLogSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/subscribers/{subscriberId}/notification\n  method: post\n  operationId: CreateSubscriberNotification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n  \
  \    - abnormal\n      - high-value\n    audit: required\n- path: /v1/subscribers/{subscriberId}/notification\n  method: delete\n  operationId: DeleteSubscriberNotification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/subscribers/{subscriberId}/notification\n  method: put\n  operationId: UpdateSubscriberNotification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/subscribers\n  method: post\n  operationId: CreateSubscriber\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/subscribers\n  method: get\n  operationId: ListSubscribers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/subscribers/{subscriberId}\n  method: get\n  operationId: GetSubscriber\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/subscribers/{subscriberId}\n  method: put\n  operationId: UpdateSubscriber\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n-\
  \ path: /v1/subscribers/{subscriberId}\n  method: delete\n  operationId: DeleteSubscriber\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tags/{resourceArn}\n  method: get\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tags/{resourceArn}\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tags/{resourceArn}\n  method: delete\n\
  \  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/amazon-security-lake/agentic-access/amazon-security-lake-agentic-access.yml
summary_line: 35 operations · 24 acting
tags:
- Amazon Web Services
- Data Lake
- Security
- SIEM
- Threat Detection
---
