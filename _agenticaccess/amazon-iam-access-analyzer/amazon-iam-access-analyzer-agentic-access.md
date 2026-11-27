---
acting_count: 23
action_class_counts:
  acting: 23
  connected: 21
api_specs:
- filename: amazon-iam-access-analyzer-access-preview-api-openapi.yml
  format: yaml
  label: Amazon IAM Access Analyzer Access Preview API
  slug: amazon-iam-access-analyzer-access-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-iam-access-analyzer/openapi/amazon-iam-access-analyzer-access-preview-api-openapi.yml
- filename: amazon-iam-access-analyzer-analyzed-resource-api-openapi.yml
  format: yaml
  label: Amazon IAM Access Analyzer Analyzed Resource API
  slug: amazon-iam-access-analyzer-analyzed-resource-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-iam-access-analyzer/openapi/amazon-iam-access-analyzer-analyzed-resource-api-openapi.yml
- filename: amazon-iam-access-analyzer-analyzer-api-openapi.yml
  format: yaml
  label: Amazon IAM Access Analyzer API
  slug: amazon-iam-access-analyzer-analyzer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-iam-access-analyzer/openapi/amazon-iam-access-analyzer-analyzer-api-openapi.yml
- filename: amazon-iam-access-analyzer-archive-rule-api-openapi.yml
  format: yaml
  label: Amazon IAM Access Analyzer Archive Rule API
  slug: amazon-iam-access-analyzer-archive-rule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-iam-access-analyzer/openapi/amazon-iam-access-analyzer-archive-rule-api-openapi.yml
- filename: amazon-iam-access-analyzer-finding-api-openapi.yml
  format: yaml
  label: Amazon IAM Access Analyzer Finding API
  slug: amazon-iam-access-analyzer-finding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-iam-access-analyzer/openapi/amazon-iam-access-analyzer-finding-api-openapi.yml
- filename: amazon-iam-access-analyzer-policy-api-openapi.yml
  format: yaml
  label: Amazon IAM Access Analyzer Policy API
  slug: amazon-iam-access-analyzer-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-iam-access-analyzer/openapi/amazon-iam-access-analyzer-policy-api-openapi.yml
- filename: amazon-iam-access-analyzer-resource-api-openapi.yml
  format: yaml
  label: Amazon IAM Access Analyzer Resource API
  slug: amazon-iam-access-analyzer-resource-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-iam-access-analyzer/openapi/amazon-iam-access-analyzer-resource-api-openapi.yml
- filename: amazon-iam-access-analyzer-tags-api-openapi.yml
  format: yaml
  label: Amazon IAM Access Analyzer Tags API
  slug: amazon-iam-access-analyzer-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-iam-access-analyzer/openapi/amazon-iam-access-analyzer-tags-api-openapi.yml
- filename: amazon-iam-access-analyzer-operations-api-openapi.yml
  format: yaml
  label: Amazon IAM Access Analyzer Iam Access Analyzer Operations API
  slug: amazon-iam-access-analyzer-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-iam-access-analyzer/openapi/amazon-iam-access-analyzer-operations-api-openapi.yml
consequence_counts:
  read: 21
  write: 23
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon IAM Access Analyzer Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 44
overview: 'Amazon IAM Access Analyzer exposes 44 API operations that an AI agent could call, of which 23 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read and 23 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon IAM Access Analyzer
provider_slug: amazon-iam-access-analyzer
slug: amazon-iam-access-analyzer-agentic-access
source_filename: amazon-iam-access-analyzer-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-iam-access-analyzer-access-preview-api-openapi.yml, openapi/amazon-iam-access-analyzer-analyzed-resource-api-openapi.yml,\n  openapi/amazon-iam-access-analyzer-analyzer-api-openapi.yml, openapi/amazon-iam-access-analyzer-archive-rule-api-openapi.yml,\n  openapi/amazon-iam-access-analyzer-finding-api-openapi.yml, openapi/amazon-iam-access-analyzer-operations-api-openapi.yml,\n  openapi/amazon-iam-access-analyzer-policy-api-openapi.yml, openapi/amazon-iam-access-analyzer-resource-api-openapi.yml,\n  openapi/amazon-iam-access-analyzer-tags-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 44\n  by_action_class:\n    acting: 23\n    connected: 21\n  by_consequence:\n\
  \    write: 23\n    read: 21\n  human_in_the_loop_required: 0\noperations:\n- path: /access-preview\n  method: put\n  operationId: CreateAccessPreview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /access-preview\n  method: get\n  operationId: ListAccessPreviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /access-preview/{accessPreviewId}\n  method: get\n  operationId: GetAccessPreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /access-preview/{accessPreviewId}\n  method: post\n  operationId: ListAccessPreviewFindings\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analyzed-resource\n  method: get\n  operationId: GetAnalyzedResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analyzed-resource\n  method: post\n  operationId: ListAnalyzedResources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analyzer/findings/statistics\n  method: post\n  operationId: GetFindingsStatistics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analyzer\n  method: put\n  operationId: CreateAnalyzer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n  \
  \  token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /analyzer\n  method: get\n  operationId: ListAnalyzers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analyzer/{analyzerName}\n  method: get\n  operationId: GetAnalyzer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analyzer/{analyzerName}\n  method: put\n  operationId: UpdateAnalyzer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /analyzer/{analyzerName}\n  method: delete\n\
  \  operationId: DeleteAnalyzer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /analyzer/{analyzerName}/archive-rule\n  method: put\n  operationId: CreateArchiveRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /analyzer/{analyzerName}/archive-rule\n  method: get\n  operationId: ListArchiveRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analyzer/{analyzerName}/archive-rule/{ruleName}\n  method: get\n  operationId:\
  \ GetArchiveRule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analyzer/{analyzerName}/archive-rule/{ruleName}\n  method: put\n  operationId: UpdateArchiveRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /analyzer/{analyzerName}/archive-rule/{ruleName}\n  method: delete\n  operationId: DeleteArchiveRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /archive-rule\n  method: put\n  operationId: ApplyArchiveRule\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /analyzer/{analyzerName}/archive-rule\n  method: put\n  operationId: CreateArchiveRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /analyzer/{analyzerName}/archive-rule\n  method: get\n  operationId: ListArchiveRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analyzer/{analyzerName}/archive-rule/{ruleName}\n  method: get\n  operationId: GetArchiveRule\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analyzer/{analyzerName}/archive-rule/{ruleName}\n  method: put\n  operationId: UpdateArchiveRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /analyzer/{analyzerName}/archive-rule/{ruleName}\n  method: delete\n  operationId: DeleteArchiveRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finding/{id}\n  method: get\n  operationId: GetFinding\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /finding\n  method: post\n  operationId: ListFindings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /finding\n  method: put\n  operationId: UpdateFindings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /service-linked-analyzer\n  method: put\n  operationId: CreateServiceLinkedAnalyzer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /service-linked-analyzer/{analyzerName}\n  method: delete\n  operationId: DeleteServiceLinkedAnalyzer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recommendation/{id}\n  method: post\n  operationId: GenerateFindingRecommendation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recommendation/{id}\n  method: get\n  operationId: GetFindingRecommendation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /findingv2/{id}\n  method: get\n  operationId: GetFindingV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /findingv2\n  method: post\n  operationId: ListFindingsV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /policy/generation/{jobId}\n  method: put\n  operationId: CancelPolicyGeneration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /policy/generation/{jobId}\n  method: get\n  operationId: GetGeneratedPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n- path: /policy/check-access-not-granted\n  method: post\n  operationId: CheckAccessNotGranted\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /policy/check-no-new-access\n  method: post\n  operationId: CheckNoNewAccess\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /policy/check-no-public-access\n  method: post\n  operationId: CheckNoPublicAccess\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /policy/generation\n  method: get\n  operationId: ListPolicyGenerations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /policy/generation\n  method: put\n  operationId: StartPolicyGeneration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /policy/validation\n  method: post\n  operationId: ValidatePolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /resource/scan\n  method: post\n  operationId: StartResourceScan\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/{resourceArn}\n  method: get\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags/{resourceArn}\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/{resourceArn}\n  method: delete\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/amazon-iam-access-analyzer/agentic-access/amazon-iam-access-analyzer-agentic-access.yml
summary_line: 44 operations · 23 acting
tags:
- Access Control
- Amazon Web Services
- Compliance
- Identity and Access Management
- Policy Management
- Security
---
