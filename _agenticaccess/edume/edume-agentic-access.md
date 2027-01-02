---
acting_count: 15
action_class_counts:
  acting: 15
  connected: 21
api_specs:
- filename: edume-contents-api-openapi.yml
  format: yaml
  label: EduMe Contents API
  slug: edume-contents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edume/openapi/edume-contents-api-openapi.yml
- filename: edume-groups-and-teams-api-openapi.yml
  format: yaml
  label: EduMe Groups and Teams API
  slug: edume-groups-and-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edume/openapi/edume-groups-and-teams-api-openapi.yml
- filename: edume-seamless-links-api-openapi.yml
  format: yaml
  label: EduMe Seamless Links API
  slug: edume-seamless-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edume/openapi/edume-seamless-links-api-openapi.yml
- filename: edume-stats-api-openapi.yml
  format: yaml
  label: EduMe Stats API
  slug: edume-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edume/openapi/edume-stats-api-openapi.yml
- filename: edume-status-api-openapi.yml
  format: yaml
  label: EduMe Status API
  slug: edume-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edume/openapi/edume-status-api-openapi.yml
- filename: edume-tags-api-openapi.yml
  format: yaml
  label: EduMe Tags API
  slug: edume-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edume/openapi/edume-tags-api-openapi.yml
- filename: edume-users-api-openapi.yml
  format: yaml
  label: EduMe Users API
  slug: edume-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edume/openapi/edume-users-api-openapi.yml
consequence_counts:
  physical: 2
  read: 21
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: EduMe Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /public/course/{courseId}/reminders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /public/guide/{guideId}/reminders
operation_count: 36
overview: 'EduMe exposes 36 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read, 13 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: EduMe
provider_slug: edume
slug: edume-agentic-access
source_filename: edume-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: generated\nsource: openapi/edume-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 36\n  by_action_class:\n    connected: 21\n    acting: 15\n  by_consequence:\n    read: 21\n    write: 13\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /public/courses\n  method: get\n  operationId: getPublicCourses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/getCourseLink\n  method: get\n  operationId: getPublicGetcourselink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /public/getDashboardLink\n  method: get\n  operationId: getPublicGetdashboardlink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/getGuideLink\n  method: get\n  operationId: getPublicGetguidelink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/getKnowledgeHubLink\n  method: get\n  operationId: getPublicGetknowledgehublink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/getLessonLink\n  method: get\n  operationId: getPublicGetlessonlink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/getSurveyLink\n  method: get\n  operationId: getPublicGetsurveylink\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/groups\n  method: get\n  operationId: getPublicGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/guides\n  method: get\n  operationId: getPublicGuides\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/healthCheck\n  method: get\n  operationId: getPublicHealthcheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/tags\n  method: get\n  operationId: getPublicTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /public/teams\n  method: get\n  operationId: getPublicTeams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/teams\n  method: post\n  operationId: postPublicTeams\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/userContent\n  method: get\n  operationId: getPublicUsercontent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/users\n  method: get\n  operationId: getPublicUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /public/stats/sentNotifications\n  method: get\n  operationId: getPublicStatsSentnotifications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/stats/users\n  method: get\n  operationId: getPublicStatsUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/users/{userId}/identifiers\n  method: get\n  operationId: getPublicUsersUseridIdentifiers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/users/{userId}/identifiers\n  method: post\n  operationId: postPublicUsersUseridIdentifiers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/public/stats/users\n  method: get\n  operationId: getV2PublicStatsUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/public/stats/course/{courseKeyOrId}\n  method: get\n  operationId: getV2PublicStatsCourseCoursekeyorid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/public/stats/team/{teamId}\n  method: get\n  operationId: getV2PublicStatsTeamTeamid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/public/stats/course/{courseId}\n  method: get\n  operationId: getV3PublicStatsCourseCourseid\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/course/{courseId}/retake\n  method: post\n  operationId: postPublicCourseCourseidRetake\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/course/{courseId}/reminders\n  method: post\n  operationId: postPublicCourseCourseidReminders\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/guide/{guideId}/reminders\n  method:\
  \ post\n  operationId: postPublicGuideGuideidReminders\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/team/{teamId}/user\n  method: post\n  operationId: postPublicTeamTeamidUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/users/{userId}/tags\n  method: patch\n  operationId: patchPublicUsersUseridTags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/users/{userId}/teams\n  method: patch\n  operationId: patchPublicUsersUseridTeams\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/users/{userId}/teams\n  method: put\n  operationId: putPublicUsersUseridTeams\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/teams/{teamId}\n  method: delete\n  operationId: deletePublicTeamsTeamid\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/teams/{teamId}\n  method: put\n  operationId: putPublicTeamsTeamid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/users/{userId}\n  method: delete\n  operationId: deletePublicUsersUserid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/users/{userId}\n\
  \  method: put\n  operationId: putPublicUsersUserid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/users/{userId}/identifiers/{identifierId}\n  method: delete\n  operationId: deletePublicUsersUseridIdentifiersIdentifierid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/users/{userId}/identifiers/{identifierId}\n  method: put\n  operationId: putPublicUsersUseridIdentifiersIdentifierid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/edume/agentic-access/edume-agentic-access.yml
summary_line: 36 operations · 15 acting
tags:
- Company
- Learning
- Mobile
- Training
- Workforce
---
