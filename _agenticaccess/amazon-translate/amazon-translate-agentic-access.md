---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 7
api_specs:
- filename: amazon-translate-batch-translation-api-openapi.yml
  format: yaml
  label: Amazon Translate Batch Translation API
  slug: amazon-translate-batch-translation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-translate/openapi/amazon-translate-batch-translation-api-openapi.yml
- filename: amazon-translate-terminology-api-openapi.yml
  format: yaml
  label: Amazon Translate Terminology API
  slug: amazon-translate-terminology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-translate/openapi/amazon-translate-terminology-api-openapi.yml
- filename: amazon-translate-translation-api-openapi.yml
  format: yaml
  label: Amazon Translate Translation API
  slug: amazon-translate-translation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-translate/openapi/amazon-translate-translation-api-openapi.yml
- filename: amazon-translate-operations-api-openapi.yml
  format: yaml
  label: Amazon Translate Translate Operations API
  slug: amazon-translate-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-translate/openapi/amazon-translate-operations-api-openapi.yml
- filename: amazon-translate-parallel-data-api-openapi.yml
  format: yaml
  label: Amazon Translate Translate Parallel Data API
  slug: amazon-translate-parallel-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-translate/openapi/amazon-translate-parallel-data-api-openapi.yml
consequence_counts:
  read: 7
  safety-critical: 1
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon Translate Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#StopTextTranslationJob
operation_count: 20
overview: 'Amazon Translate exposes 20 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read, 12 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon Translate
provider_slug: amazon-translate
slug: amazon-translate-agentic-access
source_filename: amazon-translate-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-translate-batch-translation-api-openapi.yml, openapi/amazon-translate-operations-api-openapi.yml,\n  openapi/amazon-translate-parallel-data-api-openapi.yml, openapi/amazon-translate-terminology-api-openapi.yml,\n  openapi/amazon-translate-translation-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 7\n    acting: 13\n  by_consequence:\n    read: 7\n    write: 12\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /#ListTextTranslationJobs\n  method: post\n  operationId: ListTextTranslationJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /#StartTextTranslationJob\n  method: post\n  operationId: StartTextTranslationJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#TranslateDocument\n  method: post\n  operationId: TranslateDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#TranslateText\n  method: post\n  operationId: TranslateText\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n  \
  \    human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeTextTranslationJob\n  method: post\n  operationId: DescribeTextTranslationJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#StopTextTranslationJob\n  method: post\n  operationId: StopTextTranslationJob\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /#ListLanguages\n  method: post\n  operationId: ListLanguages\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListTagsForResource\n  method: post\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#TagResource\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UntagResource\n  method: post\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /#CreateParallelData\n  method: post\n  operationId: CreateParallelData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteParallelData\n  method: post\n  operationId: DeleteParallelData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetParallelData\n  method: post\n  operationId: GetParallelData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListParallelData\n  method: post\n\
  \  operationId: ListParallelData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateParallelData\n  method: post\n  operationId: UpdateParallelData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteTerminology\n  method: post\n  operationId: DeleteTerminology\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetTerminology\n  method: post\n  operationId: GetTerminology\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ImportTerminology\n  method: post\n  operationId: ImportTerminology\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListTerminologies\n  method: post\n  operationId: ListTerminologies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#TranslateText\n  method: post\n  operationId: TranslateText\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n  \
  \    - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/amazon-translate/agentic-access/amazon-translate-agentic-access.yml
summary_line: 20 operations · 13 acting · 1 human-in-the-loop
tags:
- Amazon Web Services
- Language Processing
- Localization
- Machine Translation
- Natural Language Processing
- Translation
---
