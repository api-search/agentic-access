---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 13
api_specs:
- filename: amazon-mediaconvert-certificates-api-openapi.yml
  format: yaml
  label: Amazon MediaConvert Certificates API
  slug: amazon-mediaconvert-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediaconvert/openapi/amazon-mediaconvert-certificates-api-openapi.yml
- filename: amazon-mediaconvert-endpoints-api-openapi.yml
  format: yaml
  label: Amazon MediaConvert Endpoints API
  slug: amazon-mediaconvert-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediaconvert/openapi/amazon-mediaconvert-endpoints-api-openapi.yml
- filename: amazon-mediaconvert-jobs-api-openapi.yml
  format: yaml
  label: Amazon MediaConvert Jobs API
  slug: amazon-mediaconvert-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediaconvert/openapi/amazon-mediaconvert-jobs-api-openapi.yml
- filename: amazon-mediaconvert-policy-api-openapi.yml
  format: yaml
  label: Amazon MediaConvert Policy API
  slug: amazon-mediaconvert-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediaconvert/openapi/amazon-mediaconvert-policy-api-openapi.yml
- filename: amazon-mediaconvert-presets-api-openapi.yml
  format: yaml
  label: Amazon MediaConvert Presets API
  slug: amazon-mediaconvert-presets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediaconvert/openapi/amazon-mediaconvert-presets-api-openapi.yml
- filename: amazon-mediaconvert-queues-api-openapi.yml
  format: yaml
  label: Amazon MediaConvert Queues API
  slug: amazon-mediaconvert-queues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediaconvert/openapi/amazon-mediaconvert-queues-api-openapi.yml
- filename: amazon-mediaconvert-tags-api-openapi.yml
  format: yaml
  label: Amazon MediaConvert Tags API
  slug: amazon-mediaconvert-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediaconvert/openapi/amazon-mediaconvert-tags-api-openapi.yml
- filename: amazon-mediaconvert-job-templates-api-openapi.yml
  format: yaml
  label: Amazon MediaConvert Job Templates API
  slug: amazon-mediaconvert-job-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediaconvert/openapi/amazon-mediaconvert-job-templates-api-openapi.yml
- filename: amazon-mediaconvert-operations-api-openapi.yml
  format: yaml
  label: Amazon MediaConvert Mediaconvert Operations API
  slug: amazon-mediaconvert-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediaconvert/openapi/amazon-mediaconvert-operations-api-openapi.yml
consequence_counts:
  read: 13
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon MediaConvert Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 34
overview: 'Amazon MediaConvert exposes 34 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read and 21 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon MediaConvert
provider_slug: amazon-mediaconvert
slug: amazon-mediaconvert-agentic-access
source_filename: amazon-mediaconvert-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-mediaconvert-certificates-api-openapi.yml, openapi/amazon-mediaconvert-endpoints-api-openapi.yml,\n  openapi/amazon-mediaconvert-job-templates-api-openapi.yml, openapi/amazon-mediaconvert-jobs-api-openapi.yml,\n  openapi/amazon-mediaconvert-operations-api-openapi.yml, openapi/amazon-mediaconvert-policy-api-openapi.yml,\n  openapi/amazon-mediaconvert-presets-api-openapi.yml, openapi/amazon-mediaconvert-queues-api-openapi.yml,\n  openapi/amazon-mediaconvert-tags-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 34\n  by_action_class:\n    acting: 21\n    connected: 13\n  by_consequence:\n    write: 21\n    read: 13\n  human_in_the_loop_required: 0\noperations:\n-\
  \ path: /2017-08-29/certificates\n  method: post\n  operationId: AssociateCertificate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2017-08-29/certificates/{Arn}\n  method: delete\n  operationId: DisassociateCertificate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2017-08-29/endpoints\n  method: post\n  operationId: DescribeEndpoints\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2017-08-29/jobTemplates\n  method: post\n  operationId: CreateJobTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2017-08-29/jobTemplates\n  method: get\n  operationId: ListJobTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2017-08-29/jobTemplates/{Name}\n  method: delete\n  operationId: DeleteJobTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /2017-08-29/jobTemplates/{Name}\n  method: get\n  operationId: GetJobTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2017-08-29/jobTemplates/{Name}\n  method: put\n  operationId: UpdateJobTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2017-08-29/jobs/{Id}\n  method: delete\n  operationId: CancelJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /2017-08-29/jobs/{Id}\n  method: get\n  operationId: GetJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2017-08-29/jobs\n  method: post\n  operationId: CreateJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2017-08-29/jobs\n  method: get\n  operationId: ListJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2017-08-29/resourceShares\n  method: post\n  operationId: CreateResourceShare\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2017-08-29/jobsQueries/{Id}\n  method: get\n  operationId: GetJobsQueryResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2017-08-29/jobsQueries\n  method: post\n  operationId: StartJobsQuery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2017-08-29/versions\n  method: get\n  operationId: ListVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2017-08-29/probe\n  method: post\n  operationId:\
  \ Probe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2017-08-29/search\n  method: get\n  operationId: SearchJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2017-08-29/policy\n  method: delete\n  operationId: DeletePolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2017-08-29/policy\n  method: get\n  operationId: GetPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n   \
  \ subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2017-08-29/policy\n  method: put\n  operationId: PutPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2017-08-29/presets\n  method: post\n  operationId: CreatePreset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2017-08-29/presets\n  method: get\n  operationId: ListPresets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2017-08-29/presets/{Name}\n\
  \  method: delete\n  operationId: DeletePreset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2017-08-29/presets/{Name}\n  method: get\n  operationId: GetPreset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2017-08-29/presets/{Name}\n  method: put\n  operationId: UpdatePreset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2017-08-29/queues\n  method: post\n  operationId: CreateQueue\n  x-agentic-access:\n \
  \   action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2017-08-29/queues\n  method: get\n  operationId: ListQueues\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2017-08-29/queues/{Name}\n  method: delete\n  operationId: DeleteQueue\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2017-08-29/queues/{Name}\n  method: get\n  operationId: GetQueue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /2017-08-29/queues/{Name}\n  method: put\n  operationId: UpdateQueue\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2017-08-29/tags/{Arn}\n  method: get\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2017-08-29/tags/{Arn}\n  method: put\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2017-08-29/tags\n\
  \  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/amazon-mediaconvert/agentic-access/amazon-mediaconvert-agentic-access.yml
summary_line: 34 operations · 21 acting
tags:
- Amazon Web Services
- Broadcasting
- Media Processing
- Media
---
