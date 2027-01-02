---
acting_count: 22
action_class_counts:
  acting: 22
  connected: 28
api_specs:
- filename: pickfu-com-api-keys-api-openapi.yml
  format: yaml
  label: PickFu Api Keys API
  slug: pickfu-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickfu-com/openapi/pickfu-com-api-keys-api-openapi.yml
- filename: pickfu-com-help-api-openapi.yml
  format: yaml
  label: PickFu Help API
  slug: pickfu-com-help-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickfu-com/openapi/pickfu-com-help-api-openapi.yml
- filename: pickfu-com-media-api-openapi.yml
  format: yaml
  label: PickFu Media API
  slug: pickfu-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickfu-com/openapi/pickfu-com-media-api-openapi.yml
- filename: pickfu-com-playbooks-api-openapi.yml
  format: yaml
  label: PickFu Playbooks API
  slug: pickfu-com-playbooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickfu-com/openapi/pickfu-com-playbooks-api-openapi.yml
- filename: pickfu-com-projects-api-openapi.yml
  format: yaml
  label: PickFu Projects API
  slug: pickfu-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickfu-com/openapi/pickfu-com-projects-api-openapi.yml
- filename: pickfu-com-responses-api-openapi.yml
  format: yaml
  label: PickFu Responses API
  slug: pickfu-com-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickfu-com/openapi/pickfu-com-responses-api-openapi.yml
- filename: pickfu-com-semantic-search-api-openapi.yml
  format: yaml
  label: PickFu Semantic Search API
  slug: pickfu-com-semantic-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickfu-com/openapi/pickfu-com-semantic-search-api-openapi.yml
- filename: pickfu-com-surveys-api-openapi.yml
  format: yaml
  label: PickFu Surveys API
  slug: pickfu-com-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickfu-com/openapi/pickfu-com-surveys-api-openapi.yml
- filename: pickfu-com-tags-api-openapi.yml
  format: yaml
  label: PickFu Tags API
  slug: pickfu-com-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickfu-com/openapi/pickfu-com-tags-api-openapi.yml
- filename: pickfu-com-templates-api-openapi.yml
  format: yaml
  label: PickFu Templates API
  slug: pickfu-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickfu-com/openapi/pickfu-com-templates-api-openapi.yml
- filename: pickfu-com-traits-api-openapi.yml
  format: yaml
  label: PickFu Traits API
  slug: pickfu-com-traits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickfu-com/openapi/pickfu-com-traits-api-openapi.yml
- filename: pickfu-com-users-api-openapi.yml
  format: yaml
  label: PickFu Users API
  slug: pickfu-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickfu-com/openapi/pickfu-com-users-api-openapi.yml
consequence_counts:
  read: 28
  safety-critical: 1
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: PickFu Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /surveys/{id}/stop
operation_count: 50
overview: 'PickFu exposes 50 API operations that an AI agent could call, of which 22 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 28 read, 21 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PickFu
provider_slug: pickfu-com
slug: pickfu-com-agentic-access
source_filename: pickfu-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/pickfu-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 50\n  by_action_class:\n    connected: 28\n    acting: 22\n  by_consequence:\n    read: 28\n    write: 21\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /users/me\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /traits/targeting\n  method: get\n  operationId: getTargetingTraits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /traits/reporting\n  method: get\n\
  \  operationId: getReportingTraits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /help/search\n  method: get\n  operationId: searchHelpArticles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /surveys\n  method: get\n  operationId: listSurveys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /surveys\n  method: post\n  operationId: createSurvey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /semantic-search/search\n  method: post\n  operationId:\
  \ semanticSearchSurveys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /surveys/{id}/schedule\n  method: get\n  operationId: getPublicationSchedule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /surveys/{id}/schedule\n  method: put\n  operationId: savePublicationSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /surveys/{id}/schedule/publish-now\n  method: post\n  operationId: publishScheduledSurveyNow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n    \
  \  max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /surveys/{id}/schedule/cancel\n  method: post\n  operationId: cancelPublicationSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /surveys/{id}\n  method: get\n  operationId: getSurvey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /surveys/{id}\n  method: delete\n  operationId: deleteSurvey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /surveys/{id}\n  method: patch\n  operationId: updateSurvey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /surveys/{id}/responses\n  method: get\n  operationId: getSurveyResponses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /surveys/{id}/responses/{responseId}/pin\n  method: put\n  operationId: updateResponsePin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /responses/{id}/rate\n  method: post\n  operationId: rateResponse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /responses/{id}/rate\n  method: delete\n  operationId: deleteResponseRating\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /surveys/{id}/publish\n  method: post\n  operationId: publishSurvey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /surveys/{id}/stop\n  method: post\n  operationId: stopSurvey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /surveys/{id}/respondents\n  method: post\n  operationId: addRespondents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /surveys/{id}/followup-answers\n  method: get\n  operationId: getFollowupAnswers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n \
  \   subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags\n  method: get\n  operationId: listTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags\n  method: post\n  operationId: createTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates\n  method: get\n  operationId: listTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates/{id}\n  method: get\n  operationId: getTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /mockup-templates\n  method: get\n  operationId: listMockupTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mockup-backdrops\n  method: get\n  operationId: listMockupBackdrops\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects\n  method: post\n  operationId: createProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /projects/{id}\n  method: get\n  operationId: getProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{id}\n  method: patch\n  operationId: updateProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /playbooks\n  method: get\n  operationId: listPlaybooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /playbooks/{slug}\n  method: get\n  operationId: getPlaybook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /surveys/{id}/questions/{questionId}/heatmap\n  method: get\n  operationId: getHeatmap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /surveys/{id}/questions/{questionId}/click-regions\n  method: get\n  operationId: getClickRegions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /surveys/{id}/questions/{questionId}/click-regions\n  method: put\n  operationId: saveClickRegions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /surveys/{id}/questions/{questionId}/van-westendorp\n  method: get\n  operationId: getVanWestendorpResults\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /surveys/{id}/exports\n  method: get\n  operationId: getSurveyExports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /surveys/{id}/exports/csv\n  method: get\n  operationId: getSurveyExportCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-keys\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-keys\n  method: get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-keys/{id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/generate\n  method: post\n  operationId: generateMedia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/generations\n  method: post\n  operationId: submitAgentImageGeneration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n  \
  \  escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/generations\n  method: get\n  operationId: listAgentImageGenerations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/generations/{runId}\n  method: get\n  operationId: getAgentImageGeneration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/generations/messages/{messageId}\n  method: get\n  operationId: getAgentImageMessage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/generations/messages/{messageId}/realtime-token\n  method: post\n  operationId: createAgentImageRealtimeToken\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/upload\n  method: post\n  operationId: uploadMedia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/pickfu-com/agentic-access/pickfu-com-agentic-access.yml
summary_line: 50 operations · 22 acting · 1 human-in-the-loop
tags:
- Consumer Research
- Marketing
- Artificial Intelligence
- Surveys
- Real People
---
