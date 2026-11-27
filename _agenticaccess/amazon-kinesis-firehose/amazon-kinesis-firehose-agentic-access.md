---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 2
api_specs:
- filename: amazon-kinesis-firehose-delivery-streams-api-openapi.yml
  format: yaml
  label: Amazon Kinesis Data Firehose Delivery Streams API
  slug: amazon-kinesis-firehose-delivery-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-kinesis-firehose/openapi/amazon-kinesis-firehose-delivery-streams-api-openapi.yml
- filename: amazon-kinesis-firehose-operations-api-openapi.yml
  format: yaml
  label: Amazon Kinesis Data Firehose Kinesis Firehose Operations API
  slug: amazon-kinesis-firehose-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-kinesis-firehose/openapi/amazon-kinesis-firehose-operations-api-openapi.yml
consequence_counts:
  read: 2
  safety-critical: 1
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon Kinesis Data Firehose Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#StopDeliveryStreamEncryption
operation_count: 12
overview: 'Amazon Kinesis Data Firehose exposes 12 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read, 9 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon Kinesis Data Firehose
provider_slug: amazon-kinesis-firehose
slug: amazon-kinesis-firehose-agentic-access
source_filename: amazon-kinesis-firehose-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-kinesis-firehose-delivery-streams-api-openapi.yml, openapi/amazon-kinesis-firehose-operations-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    acting: 10\n    connected: 2\n  by_consequence:\n    write: 9\n    read: 2\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /#CreateDeliveryStream\n  method: post\n  operationId: CreateDeliveryStream\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /#DeleteDeliveryStream\n  method: post\n  operationId: DeleteDeliveryStream\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeDeliveryStream\n  method: post\n  operationId: DescribeDeliveryStream\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListDeliveryStreams\n  method: post\n  operationId: ListDeliveryStreams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#TagDeliveryStream\n \
  \ method: post\n  operationId: TagDeliveryStream\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UntagDeliveryStream\n  method: post\n  operationId: UntagDeliveryStream\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#PutRecord\n  method: post\n  operationId: PutRecord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /#PutRecordBatch\n  method: post\n  operationId: PutRecordBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UpdateDestination\n  method: post\n  operationId: UpdateDestination\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListTagsForDeliveryStream\n  method: post\n  operationId: ListTagsForDeliveryStream\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#StartDeliveryStreamEncryption\n\
  \  method: post\n  operationId: StartDeliveryStreamEncryption\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#StopDeliveryStreamEncryption\n  method: post\n  operationId: StopDeliveryStreamEncryption\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/amazon-kinesis-firehose/agentic-access/amazon-kinesis-firehose-agentic-access.yml
summary_line: 12 operations · 10 acting · 1 human-in-the-loop
tags:
- Analytics
- Amazon Web Services
- Data Delivery
- Streaming
---
