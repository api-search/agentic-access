---
acting_count: 23
action_class_counts:
  acting: 23
  connected: 22
api_specs:
- filename: hoshin-app-analysis-api-openapi.yml
  format: yaml
  label: Hoshin Kanri Analysis API
  slug: hoshin-app-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hoshin-app/openapi/hoshin-app-analysis-api-openapi.yml
- filename: hoshin-app-cadences-api-openapi.yml
  format: yaml
  label: Hoshin Kanri Cadences API
  slug: hoshin-app-cadences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hoshin-app/openapi/hoshin-app-cadences-api-openapi.yml
- filename: hoshin-app-elements-api-openapi.yml
  format: yaml
  label: Hoshin Kanri Elements API
  slug: hoshin-app-elements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hoshin-app/openapi/hoshin-app-elements-api-openapi.yml
- filename: hoshin-app-exports-api-openapi.yml
  format: yaml
  label: Hoshin Kanri Exports API
  slug: hoshin-app-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hoshin-app/openapi/hoshin-app-exports-api-openapi.yml
- filename: hoshin-app-ideas-api-openapi.yml
  format: yaml
  label: Hoshin Kanri Ideas API
  slug: hoshin-app-ideas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hoshin-app/openapi/hoshin-app-ideas-api-openapi.yml
- filename: hoshin-app-identity-api-openapi.yml
  format: yaml
  label: Hoshin Kanri Identity API
  slug: hoshin-app-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hoshin-app/openapi/hoshin-app-identity-api-openapi.yml
- filename: hoshin-app-matrices-api-openapi.yml
  format: yaml
  label: Hoshin Kanri Matrices API
  slug: hoshin-app-matrices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hoshin-app/openapi/hoshin-app-matrices-api-openapi.yml
- filename: hoshin-app-sharing-api-openapi.yml
  format: yaml
  label: Hoshin Kanri Sharing API
  slug: hoshin-app-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hoshin-app/openapi/hoshin-app-sharing-api-openapi.yml
- filename: hoshin-app-themes-api-openapi.yml
  format: yaml
  label: Hoshin Kanri Themes API
  slug: hoshin-app-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hoshin-app/openapi/hoshin-app-themes-api-openapi.yml
consequence_counts:
  read: 22
  safety-critical: 1
  write: 22
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Hoshin Kanri Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/matrices/{id}/shares/{shareId}
operation_count: 45
overview: 'Hoshin Kanri exposes 45 API operations that an AI agent could call, of which 23 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read, 22 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Hoshin Kanri
provider_slug: hoshin-app
slug: hoshin-app-agentic-access
source_filename: hoshin-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/hoshin-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 45\n  by_action_class:\n    connected: 22\n    acting: 23\n  by_consequence:\n    read: 22\n    write: 22\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/matrices\n  method: get\n  operationId: listMatrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/matrices\n  method: post\n  operationId: createMatrix\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/matrices/{id}\n  method: get\n  operationId: getMatrix\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/matrices/{id}\n  method: put\n  operationId: updateMatrix\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/matrices/{id}\n  method: delete\n  operationId: deleteMatrix\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/matrices/{id}/elements\n  method: post\n  operationId: createElement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/matrices/{id}/elements/{elementId}\n  method: put\n  operationId: updateElement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/matrices/{id}/elements/{elementId}\n  method: delete\n  operationId: deleteElement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n   \
  \ escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/matrices/{id}/elements/{elementId}/measurements\n  method: get\n  operationId: listMeasurements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/matrices/{id}/elements/{elementId}/measurements\n  method: put\n  operationId: recordMeasurement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/matrices/{id}/elements/{elementId}/updates\n  method: get\n  operationId: listElementUpdates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/matrices/{id}/elements/{elementId}/updates\n  method: post\n  operationId: addElementUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/matrices/{id}/elements/{elementId}/sheet\n  method: put\n  operationId: putInitiativeSheet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/matrices/{id}/elements/{elementId}/kpi-definition\n  method: put\n  operationId: putKpiDefinition\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n   \
  \ audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/matrices/{id}/correlations\n  method: put\n  operationId: setCorrelation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/matrices/{id}/completeness\n  method: get\n  operationId: getCompleteness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/matrices/{id}/image\n  method: get\n  operationId: getMatrixImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/matrices/{id}/cascade\n  method: get\n  operationId: getCascade\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/matrices/{id}/shares\n  method: get\n  operationId: listShares\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/matrices/{id}/shares\n  method: post\n  operationId: createShare\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/matrices/{id}/shares/{shareId}\n  method: delete\n  operationId: revokeShare\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n \
  \   audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/ideas\n  method: get\n  operationId: listIdeas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ideas\n  method: post\n  operationId: createIdea\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ideas/{id}\n  method: put\n  operationId: updateIdea\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/exports/matrices\n  method: get\n  operationId: exportMatrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/exports/summary\n  method: get\n  operationId: exportSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/themes\n  method: get\n  operationId: listThemes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/themes/{id}\n  method: get\n  operationId: getTheme\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cadences/architecture\n  method:\
  \ get\n  operationId: getCadenceArchitecture\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agenda\n  method: get\n  operationId: getAgenda\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/meetings\n  method: post\n  operationId: createMeeting\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/meetings/{id}/complete\n  method: patch\n  operationId: completeMeeting\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/meetings/{id}/snapshot\n  method: get\n  operationId: getReviewSnapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cadences\n  method: get\n  operationId: listCadences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cadences\n  method: post\n  operationId: createCadence\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/cadences/{id}\n  method: patch\n  operationId: updateCadence\n  x-agentic-access:\n \
  \   action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/whoami\n  method: get\n  operationId: whoami\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/members\n  method: get\n  operationId: listMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/capability-requests\n  method: post\n  operationId: reportMissingCapability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n \
  \     - high-value\n    audit: required\n- path: /api/roadmaps\n  method: get\n  operationId: listRoadmaps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/roadmaps/{id}\n  method: get\n  operationId: getRoadmap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/roadmaps/{id}/assessments\n  method: post\n  operationId: openAssessment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/roadmaps/{id}/assessments/{assessmentId}\n  method: patch\n  operationId: scoreAssessment\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/roadmaps/{id}/translations/{locale}\n  method: get\n  operationId: getRoadmapTranslation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/roadmaps/{id}/translations/{locale}\n  method: put\n  operationId: putRoadmapTranslation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/hoshin-app/agentic-access/hoshin-app-agentic-access.yml
summary_line: 45 operations · 23 acting · 1 human-in-the-loop
tags:
- Software
- Manufacturing
- Artificial Intelligence
- Strategy
- Hoshin Kanri
---
