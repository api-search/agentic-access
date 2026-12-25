---
acting_count: 18
action_class_counts:
  acting: 18
  connected: 9
api_specs:
- filename: nyckel-cspreports-api-openapi.yml
  format: yaml
  label: Nyckel Csp Reports API
  slug: nyckel-cspreports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nyckel/openapi/nyckel-cspreports-api-openapi.yml
- filename: nyckel-fields-api-openapi.yml
  format: yaml
  label: Nyckel Fields API
  slug: nyckel-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nyckel/openapi/nyckel-fields-api-openapi.yml
- filename: nyckel-invoke-api-openapi.yml
  format: yaml
  label: Nyckel Invoke API
  slug: nyckel-invoke-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nyckel/openapi/nyckel-invoke-api-openapi.yml
- filename: nyckel-labels-api-openapi.yml
  format: yaml
  label: Nyckel Labels API
  slug: nyckel-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nyckel/openapi/nyckel-labels-api-openapi.yml
- filename: nyckel-samples-api-openapi.yml
  format: yaml
  label: Nyckel Samples API
  slug: nyckel-samples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nyckel/openapi/nyckel-samples-api-openapi.yml
- filename: nyckel-trainerstream-api-openapi.yml
  format: yaml
  label: Nyckel Trainer Stream API
  slug: nyckel-trainerstream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nyckel/openapi/nyckel-trainerstream-api-openapi.yml
- filename: nyckel-v1functions-api-openapi.yml
  format: yaml
  label: Nyckel V1Functions API
  slug: nyckel-v1functions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nyckel/openapi/nyckel-v1functions-api-openapi.yml
- filename: nyckel-v1functionsummaries-api-openapi.yml
  format: yaml
  label: Nyckel V1Function Summaries API
  slug: nyckel-v1functionsummaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nyckel/openapi/nyckel-v1functionsummaries-api-openapi.yml
- filename: nyckel-v1search-api-openapi.yml
  format: yaml
  label: Nyckel V1Search API
  slug: nyckel-v1search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nyckel/openapi/nyckel-v1search-api-openapi.yml
consequence_counts:
  read: 9
  write: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Nyckel Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 27
overview: 'Nyckel exposes 27 API operations that an AI agent could call, of which 18 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 18 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Nyckel
provider_slug: nyckel
slug: nyckel-agentic-access
source_filename: nyckel-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/nyckel-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 27\n  by_action_class:\n    connected: 9\n    acting: 18\n  by_consequence:\n    read: 9\n    write: 18\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/functions/{functionId}/fields\n  method: get\n  operationId: ListFields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/functions/{functionId}/fields\n  method: post\n  operationId: PostField\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/functions/{functionId}/fields/{fieldId}\n  method: get\n  operationId: GetField\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/functions/{functionId}/fields/{fieldId}\n  method: put\n  operationId: PutField\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/functions/{functionId}/fields/{fieldId}\n  method: delete\n  operationId: DeleteField\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/functions/{functionId}/invoke\n  method: post\n  operationId: InvokeFunction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/functions/{functionId}/labels\n  method: get\n  operationId: ListLabels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/functions/{functionId}/labels\n  method: post\n  operationId: PostLabel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /v1/functions/{functionId}/labels/{labelId}\n  method: get\n  operationId: GetLabel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/functions/{functionId}/labels/{labelId}\n  method: put\n  operationId: PutLabel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/functions/{functionId}/labels/{labelId}\n  method: delete\n  operationId: DeleteLabel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n  \
  \    - high-value\n    audit: required\n- path: /v1/functions/{functionId}/samples\n  method: get\n  operationId: ListSamples\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/functions/{functionId}/samples\n  method: post\n  operationId: PostSample\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/functions/{functionId}/samples\n  method: delete\n  operationId: DeleteSampleByExternalId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n   \
  \ audit: required\n- path: /v1/functions/{functionId}/samples/{sampleId}\n  method: get\n  operationId: GetSample\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/functions/{functionId}/samples/{sampleId}\n  method: delete\n  operationId: DeleteSample\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/functions/{functionId}/samples/{sampleId}/annotation\n  method: put\n  operationId: PutAnnotation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/functions/{functionId}/samples/{sampleId}/annotation\n  method: delete\n  operationId: DeleteAnnotation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/functions/{functionId}/samples/{sampleId}/sample-sets\n  method: post\n  operationId: PostSampleSetToSample\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/functions/{functionId}/samples/{sampleId}/sample-sets/{sampleSetId}\n  method: delete\n  operationId: DeleteSampleSetFromSample\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/functions\n  method: get\n  operationId: List\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/functions\n  method: post\n  operationId: PostFunction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/functions/{functionId}\n  method: get\n  operationId: GetFunction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/functions/{functionId}\n  method: put\n  operationId: PutFunction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/functions/{functionId}\n  method: delete\n  operationId: DeleteFunction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/functions/{functionId}/summary\n  method: get\n  operationId: GetFunctionSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search-functions/{functionId}/invoke\n\
  \  method: post\n  operationId: Invoke\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/nyckel/agentic-access/nyckel-agentic-access.yml
summary_line: 27 operations · 18 acting
tags:
- Company
- Machine Learning
- Artificial Intelligence
- Image Classification
- Text Classification
- Object Detection
- Computer Vision
- Similarity Search
---
