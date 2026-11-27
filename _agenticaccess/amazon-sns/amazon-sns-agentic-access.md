---
acting_count: 29
action_class_counts:
  acting: 29
  connected: 16
api_specs:
- filename: amazon-sns-amazon-sns-amazon-simple-notification-service-sns-api-api-openapi.yml
  format: yaml
  label: Amazon SNS Amazon SNS Amazon Simple Notification Service (SNS) API
  slug: amazon-sns-amazon-sns-amazon-simple-notification-service-sns-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-sns/openapi/amazon-sns-amazon-sns-amazon-simple-notification-service-sns-api-api-openapi.yml
- filename: amazon-sns-platform-applications-api-openapi.yml
  format: yaml
  label: Amazon SNS Platform Applications API
  slug: amazon-sns-platform-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-sns/openapi/amazon-sns-platform-applications-api-openapi.yml
- filename: amazon-sns-publishing-api-openapi.yml
  format: yaml
  label: Amazon SNS Publishing API
  slug: amazon-sns-publishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-sns/openapi/amazon-sns-publishing-api-openapi.yml
- filename: amazon-sns-sms-api-openapi.yml
  format: yaml
  label: Amazon SNS SMS API
  slug: amazon-sns-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-sns/openapi/amazon-sns-sms-api-openapi.yml
- filename: amazon-sns-subscriptions-api-openapi.yml
  format: yaml
  label: Amazon SNS Subscriptions API
  slug: amazon-sns-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-sns/openapi/amazon-sns-subscriptions-api-openapi.yml
- filename: amazon-sns-topics-api-openapi.yml
  format: yaml
  label: Amazon SNS Topics API
  slug: amazon-sns-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-sns/openapi/amazon-sns-topics-api-openapi.yml
- filename: amazon-sns-operations-api-openapi.yml
  format: yaml
  label: Amazon SNS Sns Operations API
  slug: amazon-sns-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-sns/openapi/amazon-sns-operations-api-openapi.yml
- filename: amazon-sns-sms-sandbox-phone-number-api-openapi.yml
  format: yaml
  label: Amazon SNS Sns Sms Sandbox Phone Number API
  slug: amazon-sns-sms-sandbox-phone-number-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-sns/openapi/amazon-sns-sms-sandbox-phone-number-api-openapi.yml
consequence_counts:
  read: 16
  write: 29
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon SNS Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 45
overview: 'Amazon SNS exposes 45 API operations that an AI agent could call, of which 29 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read and 29 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon SNS
provider_slug: amazon-sns
slug: amazon-sns-agentic-access
source_filename: amazon-sns-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-sns-amazon-sns-amazon-simple-notification-service-sns-api-api-openapi.yml,\n  openapi/amazon-sns-operations-api-openapi.yml, openapi/amazon-sns-platform-applications-api-openapi.yml,\n  openapi/amazon-sns-publishing-api-openapi.yml, openapi/amazon-sns-sms-api-openapi.yml, openapi/amazon-sns-sms-sandbox-phone-number-api-openapi.yml,\n  openapi/amazon-sns-subscriptions-api-openapi.yml, openapi/amazon-sns-topics-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 45\n  by_action_class:\n    connected: 16\n    acting: 29\n  by_consequence:\n    read: 16\n    write: 29\n  human_in_the_loop_required: 0\noperations:\n- path: /?Action=ListTagsForResource\n  method: post\n\
  \  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /?Action=TagResource\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=UntagResource\n  method: post\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=CheckIfPhoneNumberIsOptedOut\n  method: post\n  operationId: CheckIfPhoneNumberIsOptedOut\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=ConfirmSubscription\n  method: post\n  operationId: ConfirmSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=OptInPhoneNumber\n  method: post\n  operationId: OptInPhoneNumber\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=Publish\n\
  \  method: post\n  operationId: Publish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=PublishBatch\n  method: post\n  operationId: PublishBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=Subscribe\n  method: post\n  operationId: Subscribe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n  \
  \  audit: required\n- path: /?Action=Unsubscribe\n  method: post\n  operationId: Unsubscribe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=VerifySMSSandboxPhoneNumber\n  method: post\n  operationId: VerifySMSSandboxPhoneNumber\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=AddPermission\n  method: post\n  operationId: AddPermission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=RemovePermission\n  method: post\n  operationId: RemovePermission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=CreatePlatformEndpoint\n  method: post\n  operationId: CreatePlatformEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DeleteEndpoint\n  method: post\n  operationId: DeleteEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n   \
  \ subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=ListEndpointsByPlatformApplication\n  method: post\n  operationId: ListEndpointsByPlatformApplication\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /?Action=GetDataProtectionPolicy\n  method: post\n  operationId: GetDataProtectionPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /?Action=PutDataProtectionPolicy\n  method: post\n  operationId: PutDataProtectionPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=GetEndpointAttributes\n  method: post\n  operationId: GetEndpointAttributes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /?Action=SetEndpointAttributes\n  method: post\n  operationId: SetEndpointAttributes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=GetPlatformApplicationAttributes\n  method: post\n  operationId: GetPlatformApplicationAttributes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /?Action=SetPlatformApplicationAttributes\n\
  \  method: post\n  operationId: SetPlatformApplicationAttributes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=SetSMSAttributes\n  method: post\n  operationId: SetSMSAttributes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=GetSMSSandboxAccountStatus\n  method: post\n  operationId: GetSMSSandboxAccountStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /?Action=GetSubscriptionAttributes\n \
  \ method: post\n  operationId: GetSubscriptionAttributes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /?Action=SetSubscriptionAttributes\n  method: post\n  operationId: SetSubscriptionAttributes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=GetTopicAttributes\n  method: post\n  operationId: GetTopicAttributes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /?Action=SetTopicAttributes\n  method: post\n  operationId: SetTopicAttributes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=ListOriginationNumbers\n  method: post\n  operationId: ListOriginationNumbers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /?Action=ListPhoneNumbersOptedOut\n  method: post\n  operationId: ListPhoneNumbersOptedOut\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /?Action=CreatePlatformApplication\n  method: post\n  operationId: CreatePlatformApplication\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /?Action=DeletePlatformApplication\n  method: post\n  operationId: DeletePlatformApplication\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=ListPlatformApplications\n  method: post\n  operationId: ListPlatformApplications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /?Action=Publish\n  method: post\n  operationId: Publish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /?Action=PublishBatch\n  method: post\n  operationId: PublishBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=CheckIfPhoneNumberIsOptedOut\n  method: post\n  operationId: CheckIfPhoneNumberIsOptedOut\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=GetSMSAttributes\n  method: post\n  operationId: GetSMSAttributes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /?Action=CreateSMSSandboxPhoneNumber\n\
  \  method: post\n  operationId: CreateSMSSandboxPhoneNumber\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DeleteSMSSandboxPhoneNumber\n  method: post\n  operationId: DeleteSMSSandboxPhoneNumber\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=ListSMSSandboxPhoneNumbers\n  method: post\n  operationId: ListSMSSandboxPhoneNumbers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /?Action=ListSubscriptions\n\
  \  method: post\n  operationId: ListSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /?Action=ListSubscriptionsByTopic\n  method: post\n  operationId: ListSubscriptionsByTopic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /?Action=CreateTopic\n  method: post\n  operationId: CreateTopic\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DeleteTopic\n  method: post\n  operationId: DeleteTopic\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n     \
  \ max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=ListTopics\n  method: post\n  operationId: ListTopics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/amazon-sns/agentic-access/amazon-sns-agentic-access.yml
summary_line: 45 operations · 29 acting
tags:
- Amazon Web Services
- Email
- Messaging
- Notification
- Pub/Sub
- Push Notifications
- SMS
---
