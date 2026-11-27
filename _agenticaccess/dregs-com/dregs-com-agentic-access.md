---
acting_count: 24
action_class_counts:
  acting: 24
  connected: 35
api_specs:
- filename: dregs-com-badge-rules-api-openapi.yml
  format: yaml
  label: Dregs Badge Rules API
  slug: dregs-com-badge-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dregs-com/openapi/dregs-com-badge-rules-api-openapi.yml
- filename: dregs-com-channels-api-openapi.yml
  format: yaml
  label: Dregs Channels API
  slug: dregs-com-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dregs-com/openapi/dregs-com-channels-api-openapi.yml
- filename: dregs-com-dashboard-api-openapi.yml
  format: yaml
  label: Dregs Dashboard API
  slug: dregs-com-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dregs-com/openapi/dregs-com-dashboard-api-openapi.yml
- filename: dregs-com-datasets-api-openapi.yml
  format: yaml
  label: Dregs Datasets API
  slug: dregs-com-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dregs-com/openapi/dregs-com-datasets-api-openapi.yml
- filename: dregs-com-devices-api-openapi.yml
  format: yaml
  label: Dregs Devices API
  slug: dregs-com-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dregs-com/openapi/dregs-com-devices-api-openapi.yml
- filename: dregs-com-escalation-rules-api-openapi.yml
  format: yaml
  label: Dregs Escalation Rules API
  slug: dregs-com-escalation-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dregs-com/openapi/dregs-com-escalation-rules-api-openapi.yml
- filename: dregs-com-escalations-api-openapi.yml
  format: yaml
  label: Dregs Escalations API
  slug: dregs-com-escalations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dregs-com/openapi/dregs-com-escalations-api-openapi.yml
- filename: dregs-com-events-api-openapi.yml
  format: yaml
  label: Dregs Events API
  slug: dregs-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dregs-com/openapi/dregs-com-events-api-openapi.yml
- filename: dregs-com-groups-api-openapi.yml
  format: yaml
  label: Dregs Groups API
  slug: dregs-com-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dregs-com/openapi/dregs-com-groups-api-openapi.yml
- filename: dregs-com-identities-api-openapi.yml
  format: yaml
  label: Dregs Identities API
  slug: dregs-com-identities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dregs-com/openapi/dregs-com-identities-api-openapi.yml
- filename: dregs-com-mappings-api-openapi.yml
  format: yaml
  label: Dregs Mappings API
  slug: dregs-com-mappings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dregs-com/openapi/dregs-com-mappings-api-openapi.yml
consequence_counts:
  read: 35
  write: 24
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Dregs Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 59
overview: 'Dregs exposes 59 API operations that an AI agent could call, of which 24 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 35 read and 24 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Dregs
provider_slug: dregs-com
slug: dregs-com-agentic-access
source_filename: dregs-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/dregs-com-badge-rules-api-openapi.yml, openapi/dregs-com-channels-api-openapi.yml,\n  openapi/dregs-com-dashboard-api-openapi.yml, openapi/dregs-com-datasets-api-openapi.yml, openapi/dregs-com-devices-api-openapi.yml,\n  openapi/dregs-com-escalation-rules-api-openapi.yml, openapi/dregs-com-escalations-api-openapi.yml,\n  openapi/dregs-com-events-api-openapi.yml, openapi/dregs-com-groups-api-openapi.yml, openapi/dregs-com-identities-api-openapi.yml,\n  openapi/dregs-com-mappings-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 59\n  by_action_class:\n    connected: 35\n    acting: 24\n  by_consequence:\n    read: 35\n    write: 24\n  human_in_the_loop_required: 0\noperations:\n\
  - path: /api/badge-rules\n  method: get\n  operationId: listBadgeRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/badge-rules\n  method: post\n  operationId: createBadgeRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/badge-rules/{id}\n  method: get\n  operationId: getBadgeRule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/badge-rules/{id}\n  method: delete\n  operationId: deleteBadgeRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n  \
  \    max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/badge-rules/{id}\n  method: patch\n  operationId: updateBadgeRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/channels\n  method: get\n  operationId: listChannels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/channels\n  method: post\n  operationId: createChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/channels/{id}/test\n  method: post\n  operationId: testChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/channels/{id}\n  method: get\n  operationId: getChannel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/channels/{id}\n  method: delete\n  operationId: deleteChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/channels/{id}\n\
  \  method: patch\n  operationId: updateChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/channels/{id}/deliveries\n  method: get\n  operationId: listChannelDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/dashboard/timeseries\n  method: get\n  operationId: getDashboardTimeseries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/dashboard/stats\n  method: get\n  operationId: getDashboardStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/dashboard/score-distribution\n  method: get\n  operationId: getScoreDistribution\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/dashboard/rule-activity\n  method: get\n  operationId: getRuleActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/dashboard/recently-active\n  method: get\n  operationId: getRecentlyActive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/dashboard/attention\n  method: get\n  operationId: getAttention\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/datasets/{slug}/entries\n  method:\
  \ get\n  operationId: listDatasetEntries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/datasets/{slug}/entries\n  method: post\n  operationId: addDatasetEntry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/datasets/{slug}/entries\n  method: delete\n  operationId: removeDatasetEntry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/datasets\n  method: get\n  operationId: listDatasets\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/devices/{fingerprint}\n  method: get\n  operationId: getDevice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/devices/{fingerprint}\n  method: patch\n  operationId: updateDevice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/devices\n  method: get\n  operationId: listDevices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/escalation-rules\n  method: get\n  operationId: listEscalationRules\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/escalation-rules\n  method: post\n  operationId: createEscalationRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/escalation-rules/preview\n  method: post\n  operationId: previewEscalationRule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/escalation-rules/{id}\n  method: get\n  operationId: getEscalationRule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/escalation-rules/{id}\n\
  \  method: delete\n  operationId: deleteEscalationRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/escalation-rules/{id}\n  method: patch\n  operationId: updateEscalationRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/escalations/{id}\n  method: get\n  operationId: getEscalation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/escalations/{id}\n  method: patch\n  operationId: updateEscalation\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/escalations\n  method: get\n  operationId: listEscalations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/escalations/summary\n  method: get\n  operationId: getEscalationSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/events\n  method: get\n  operationId: listEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/events\n  method: post\n  operationId: trackEvent\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/events/{id}\n  method: get\n  operationId: getEvent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/groups/{type}/{id}/identities/{identityId}\n  method: put\n  operationId: addGroupIdentity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/groups/{type}/{id}/identities/{identityId}\n  method: delete\n  operationId: removeGroupIdentity\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/groups\n  method: get\n  operationId: listGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/groups\n  method: post\n  operationId: createGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/groups/{type}/{id}\n  method: get\n  operationId: getGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/groups/{type}/{id}\n  method: patch\n  operationId: updateGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/identities/{id}/actions/review\n  method: post\n  operationId: reviewIdentity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/identities/{id}/actions/analyze\n  method: post\n  operationId: analyzeIdentity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/identities/{id}\n  method: get\n  operationId: getIdentity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/identities/{id}\n  method: patch\n  operationId: updateIdentity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/identities\n  method: get\n  operationId: listIdentities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/identities/{id}/scores\n  method: get\n  operationId: getIdentityScores\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/identities/{id}/reviews\n  method: get\n  operationId: listIdentityReviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/identities/{id}/links\n  method: get\n  operationId: getIdentityLinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/identities/{id}/history\n  method: get\n  operationId: getScoreHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/identities/{id}/analysis\n  method: get\n  operationId: getIdentityAnalysis\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/identities/{id}/analysis/{cycleId}\n  method: get\n  operationId: getAnalysisCycle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mappings\n  method: get\n  operationId: listMappings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mappings\n  method: put\n  operationId: setMapping\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mappings/discovery\n  method: get\n  operationId: getMappingDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mappings/{id}\n  method: delete\n  operationId: deleteMapping\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/dregs-com/agentic-access/dregs-com-agentic-access.yml
summary_line: 59 operations · 24 acting
tags:
- Fraud Prevention
- Abuse Prevention
- Identity Scoring
- Bot Detection
- Account Verification
---
