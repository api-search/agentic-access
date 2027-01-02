---
acting_count: 18
action_class_counts:
  acting: 18
  connected: 16
api_specs:
- filename: voicepanel-account-api-openapi.yml
  format: yaml
  label: Voicepanel Account API
  slug: voicepanel-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicepanel/openapi/voicepanel-account-api-openapi.yml
- filename: voicepanel-distributions-api-openapi.yml
  format: yaml
  label: Voicepanel Distributions API
  slug: voicepanel-distributions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicepanel/openapi/voicepanel-distributions-api-openapi.yml
- filename: voicepanel-responses-api-openapi.yml
  format: yaml
  label: Voicepanel Responses API
  slug: voicepanel-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicepanel/openapi/voicepanel-responses-api-openapi.yml
- filename: voicepanel-stimuli-api-openapi.yml
  format: yaml
  label: Voicepanel Stimuli API
  slug: voicepanel-stimuli-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicepanel/openapi/voicepanel-stimuli-api-openapi.yml
- filename: voicepanel-studies-api-openapi.yml
  format: yaml
  label: Voicepanel Studies API
  slug: voicepanel-studies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicepanel/openapi/voicepanel-studies-api-openapi.yml
- filename: voicepanel-webhooks-api-openapi.yml
  format: yaml
  label: Voicepanel Webhooks API
  slug: voicepanel-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicepanel/openapi/voicepanel-webhooks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 16
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Voicepanel Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/webhook_endpoints/{endpoint_id}/test
operation_count: 34
overview: 'Voicepanel exposes 34 API operations that an AI agent could call, of which 18 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read, 17 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Voicepanel
provider_slug: voicepanel
slug: voicepanel-agentic-access
source_filename: voicepanel-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/voicepanel-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 34\n  by_action_class:\n    connected: 16\n    acting: 18\n  by_consequence:\n    read: 16\n    write: 17\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/studies\n  method: get\n  operationId: listStudies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/studies\n\
  \  method: post\n  operationId: createStudy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/studies/{study_id}\n  method: get\n  operationId: getStudy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/studies/{study_id}\n  method: patch\n  operationId: updateStudy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/distributions\n  method: get\n  operationId: listDistributions\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/distributions\n  method: post\n  operationId: createDistribution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/distributions/{distribution_id}\n  method: get\n  operationId: getDistribution\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/distributions/{distribution_id}\n  method: patch\n  operationId: updateDistribution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/distributions/{distribution_id}/sub_quotas\n  method: get\n  operationId: getDistributionQuotaProgress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/distributions/{distribution_id}/publish\n  method: post\n  operationId: publishDistribution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/distributions/{distribution_id}/status\n  method: patch\n  operationId: updateDistributionStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/stimuli/{stimulus_id}/access\n  method: get\n  operationId: checkStimulusAccess\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stimuli/{stimulus_id}/claim\n  method: post\n  operationId: claimStimulus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/distributions/{distribution_id}/study-version\n  method: get\n  operationId: getDistributionStudyVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v1/distributions/{distribution_id}/study-version\n  method: post\n  operationId: updateDistributionStudyVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/stimuli/{stimulus_id}/metadata\n  method: get\n  operationId: getStimulusMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stimuli/{stimulus_id}/metadata\n  method: put\n  operationId: replaceStimulusMetadata\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n    \
  \  - high-value\n    audit: required\n- path: /api/v1/stimuli/{stimulus_id}/metadata\n  method: patch\n  operationId: mergeStimulusMetadata\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/stimuli/{stimulus_id}/metadata/{key}\n  method: get\n  operationId: getStimulusMetadataAttribute\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stimuli/{stimulus_id}/metadata/{key}\n  method: put\n  operationId: setStimulusMetadataAttribute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/stimuli/{stimulus_id}/metadata/{key}\n  method: delete\n  operationId: deleteStimulusMetadataAttribute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/responses\n  method: get\n  operationId: listResponses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/responses/{response_id}\n  method: get\n  operationId: getResponse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/responses/{response_id}/recordings\n  method: get\n  operationId: listResponseRecordings\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhook_endpoints\n  method: get\n  operationId: listWebhookEndpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhook_endpoints\n  method: post\n  operationId: createWebhookEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhook_endpoints/{endpoint_id}\n  method: get\n  operationId: getWebhookEndpoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhook_endpoints/{endpoint_id}\n\
  \  method: patch\n  operationId: updateWebhookEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhook_endpoints/{endpoint_id}\n  method: delete\n  operationId: deleteWebhookEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhook_endpoints/{endpoint_id}/rotate_secret\n  method: post\n  operationId: rotateWebhookEndpointSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhook_endpoints/{endpoint_id}/test\n  method: post\n  operationId: testWebhookEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhook_endpoints/{endpoint_id}/deliveries\n  method: get\n  operationId: listWebhookDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhook_endpoints/{endpoint_id}/deliveries/{delivery_id}/retry\n  method: post\n  operationId: retryWebhookDelivery\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/voicepanel/agentic-access/voicepanel-agentic-access.yml
summary_line: 34 operations · 18 acting
tags:
- Company
- User Research
- Market Research
- Surveys
- Voice
- Artificial Intelligence
- MCP
- Webhook
---
