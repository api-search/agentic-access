---
acting_count: 26
action_class_counts:
  acting: 26
  connected: 18
api_specs:
- filename: amazon-transcribe-transcription-jobs-api-openapi.yml
  format: yaml
  label: Amazon Transcribe Transcription Jobs API
  slug: amazon-transcribe-transcription-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-transcribe/openapi/amazon-transcribe-transcription-jobs-api-openapi.yml
- filename: amazon-transcribe-vocabularies-api-openapi.yml
  format: yaml
  label: Amazon Transcribe Vocabularies API
  slug: amazon-transcribe-vocabularies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-transcribe/openapi/amazon-transcribe-vocabularies-api-openapi.yml
- filename: amazon-transcribe-call-analytics-category-api-openapi.yml
  format: yaml
  label: Amazon Transcribe Transcribe Call Analytics Category API
  slug: amazon-transcribe-call-analytics-category-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-transcribe/openapi/amazon-transcribe-call-analytics-category-api-openapi.yml
- filename: amazon-transcribe-call-analytics-job-api-openapi.yml
  format: yaml
  label: Amazon Transcribe Transcribe Call Analytics Job API
  slug: amazon-transcribe-call-analytics-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-transcribe/openapi/amazon-transcribe-call-analytics-job-api-openapi.yml
- filename: amazon-transcribe-language-model-api-openapi.yml
  format: yaml
  label: Amazon Transcribe Transcribe Language Model API
  slug: amazon-transcribe-language-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-transcribe/openapi/amazon-transcribe-language-model-api-openapi.yml
- filename: amazon-transcribe-medical-scribe-job-api-openapi.yml
  format: yaml
  label: Amazon Transcribe Transcribe Medical Scribe Job API
  slug: amazon-transcribe-medical-scribe-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-transcribe/openapi/amazon-transcribe-medical-scribe-job-api-openapi.yml
- filename: amazon-transcribe-medical-transcription-job-api-openapi.yml
  format: yaml
  label: Amazon Transcribe Transcribe Medical Transcription Job API
  slug: amazon-transcribe-medical-transcription-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-transcribe/openapi/amazon-transcribe-medical-transcription-job-api-openapi.yml
- filename: amazon-transcribe-medical-vocabulary-api-openapi.yml
  format: yaml
  label: Amazon Transcribe Transcribe Medical Vocabulary API
  slug: amazon-transcribe-medical-vocabulary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-transcribe/openapi/amazon-transcribe-medical-vocabulary-api-openapi.yml
- filename: amazon-transcribe-operations-api-openapi.yml
  format: yaml
  label: Amazon Transcribe Transcribe Operations API
  slug: amazon-transcribe-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-transcribe/openapi/amazon-transcribe-operations-api-openapi.yml
- filename: amazon-transcribe-vocabulary-filter-api-openapi.yml
  format: yaml
  label: Amazon Transcribe Transcribe Vocabulary Filter API
  slug: amazon-transcribe-vocabulary-filter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-transcribe/openapi/amazon-transcribe-vocabulary-filter-api-openapi.yml
consequence_counts:
  read: 18
  write: 26
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon Transcribe Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 44
overview: 'Amazon Transcribe exposes 44 API operations that an AI agent could call, of which 26 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read and 26 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon Transcribe
provider_slug: amazon-transcribe
slug: amazon-transcribe-agentic-access
source_filename: amazon-transcribe-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-transcribe-call-analytics-category-api-openapi.yml, openapi/amazon-transcribe-call-analytics-job-api-openapi.yml,\n  openapi/amazon-transcribe-language-model-api-openapi.yml, openapi/amazon-transcribe-medical-scribe-job-api-openapi.yml,\n  openapi/amazon-transcribe-medical-transcription-job-api-openapi.yml, openapi/amazon-transcribe-medical-vocabulary-api-openapi.yml,\n  openapi/amazon-transcribe-operations-api-openapi.yml, openapi/amazon-transcribe-transcription-jobs-api-openapi.yml,\n  openapi/amazon-transcribe-vocabularies-api-openapi.yml, openapi/amazon-transcribe-vocabulary-filter-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 44\n  by_action_class:\n  \
  \  acting: 26\n    connected: 18\n  by_consequence:\n    write: 26\n    read: 18\n  human_in_the_loop_required: 0\noperations:\n- path: /#CreateCallAnalyticsCategory\n  method: post\n  operationId: CreateCallAnalyticsCategory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteCallAnalyticsCategory\n  method: post\n  operationId: DeleteCallAnalyticsCategory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetCallAnalyticsCategory\n  method: post\n  operationId: GetCallAnalyticsCategory\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListCallAnalyticsCategories\n  method: post\n  operationId: ListCallAnalyticsCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateCallAnalyticsCategory\n  method: post\n  operationId: UpdateCallAnalyticsCategory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteCallAnalyticsJob\n  method: post\n  operationId: DeleteCallAnalyticsJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetCallAnalyticsJob\n  method: post\n  operationId: GetCallAnalyticsJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListCallAnalyticsJobs\n  method: post\n  operationId: ListCallAnalyticsJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#StartCallAnalyticsJob\n  method: post\n  operationId: StartCallAnalyticsJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateLanguageModel\n  method: post\n  operationId: CreateLanguageModel\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteLanguageModel\n  method: post\n  operationId: DeleteLanguageModel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeLanguageModel\n  method: post\n  operationId: DescribeLanguageModel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /#ListLanguageModels\n  method: post\n  operationId: ListLanguageModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateLanguageModel\n  method: post\n  operationId: UpdateLanguageModel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteMedicalScribeJob\n  method: post\n  operationId: DeleteMedicalScribeJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetMedicalScribeJob\n  method: post\n\
  \  operationId: GetMedicalScribeJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListMedicalScribeJobs\n  method: post\n  operationId: ListMedicalScribeJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#StartMedicalScribeJob\n  method: post\n  operationId: StartMedicalScribeJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteMedicalTranscriptionJob\n  method: post\n  operationId: DeleteMedicalTranscriptionJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n  \
  \  token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetMedicalTranscriptionJob\n  method: post\n  operationId: GetMedicalTranscriptionJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListMedicalTranscriptionJobs\n  method: post\n  operationId: ListMedicalTranscriptionJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#StartMedicalTranscriptionJob\n  method: post\n  operationId: StartMedicalTranscriptionJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /#CreateMedicalVocabulary\n  method: post\n  operationId: CreateMedicalVocabulary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteMedicalVocabulary\n  method: post\n  operationId: DeleteMedicalVocabulary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetMedicalVocabulary\n  method: post\n  operationId: GetMedicalVocabulary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListMedicalVocabularies\n\
  \  method: post\n  operationId: ListMedicalVocabularies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateMedicalVocabulary\n  method: post\n  operationId: UpdateMedicalVocabulary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListTagsForResource\n  method: post\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#TagResource\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UntagResource\n  method: post\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteTranscriptionJob\n  method: post\n  operationId: DeleteTranscriptionJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetTranscriptionJob\n  method: post\n  operationId: GetTranscriptionJob\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListTranscriptionJobs\n  method: post\n  operationId: ListTranscriptionJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#StartTranscriptionJob\n  method: post\n  operationId: StartTranscriptionJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateVocabulary\n  method: post\n  operationId: CreateVocabulary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /#DeleteVocabulary\n  method: post\n  operationId: DeleteVocabulary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetVocabulary\n  method: post\n  operationId: GetVocabulary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListVocabularies\n  method: post\n  operationId: ListVocabularies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateVocabulary\n  method: post\n  operationId: UpdateVocabulary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateVocabularyFilter\n  method: post\n  operationId: CreateVocabularyFilter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteVocabularyFilter\n  method: post\n  operationId: DeleteVocabularyFilter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetVocabularyFilter\n  method: post\n  operationId: GetVocabularyFilter\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListVocabularyFilters\n  method: post\n  operationId: ListVocabularyFilters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateVocabularyFilter\n  method: post\n  operationId: UpdateVocabularyFilter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/amazon-transcribe/agentic-access/amazon-transcribe-agentic-access.yml
summary_line: 44 operations · 26 acting
tags:
- Audio Processing
- Amazon Web Services
- Machine Learning
- Speech Recognition
- Speech-to-Text
- Transcription
---
