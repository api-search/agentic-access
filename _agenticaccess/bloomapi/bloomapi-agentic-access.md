---
acting_count: 22
action_class_counts:
  acting: 22
  connected: 28
api_specs:
- filename: bloomapi-audit-events-api-openapi.yml
  format: yaml
  label: BloomAPI Audit events API
  slug: bloomapi-audit-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-audit-events-api-openapi.yml
- filename: bloomapi-campaigns-api-openapi.yml
  format: yaml
  label: BloomAPI Campaigns API
  slug: bloomapi-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-campaigns-api-openapi.yml
- filename: bloomapi-conversations-api-openapi.yml
  format: yaml
  label: BloomAPI Conversations API
  slug: bloomapi-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-conversations-api-openapi.yml
- filename: bloomapi-member-events-api-openapi.yml
  format: yaml
  label: BloomAPI Member events API
  slug: bloomapi-member-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-member-events-api-openapi.yml
- filename: bloomapi-members-api-openapi.yml
  format: yaml
  label: BloomAPI Members API
  slug: bloomapi-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-members-api-openapi.yml
- filename: bloomapi-messages-api-openapi.yml
  format: yaml
  label: BloomAPI Messages API
  slug: bloomapi-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-messages-api-openapi.yml
- filename: bloomapi-organization-api-openapi.yml
  format: yaml
  label: BloomAPI Organization API
  slug: bloomapi-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-organization-api-openapi.yml
- filename: bloomapi-participants-api-openapi.yml
  format: yaml
  label: BloomAPI Participants API
  slug: bloomapi-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-participants-api-openapi.yml
- filename: bloomapi-patient-conversations-api-openapi.yml
  format: yaml
  label: BloomAPI Patient conversations API
  slug: bloomapi-patient-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-patient-conversations-api-openapi.yml
- filename: bloomapi-patient-imports-api-openapi.yml
  format: yaml
  label: BloomAPI Patient imports API
  slug: bloomapi-patient-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-patient-imports-api-openapi.yml
- filename: bloomapi-patient-messages-api-openapi.yml
  format: yaml
  label: BloomAPI Patient messages API
  slug: bloomapi-patient-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-patient-messages-api-openapi.yml
- filename: bloomapi-patients-api-openapi.yml
  format: yaml
  label: BloomAPI Patients API
  slug: bloomapi-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-patients-api-openapi.yml
- filename: bloomapi-phone-numbers-api-openapi.yml
  format: yaml
  label: BloomAPI Phone numbers API
  slug: bloomapi-phone-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-phone-numbers-api-openapi.yml
- filename: bloomapi-profile-api-openapi.yml
  format: yaml
  label: BloomAPI Profile API
  slug: bloomapi-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-profile-api-openapi.yml
- filename: bloomapi-reactions-api-openapi.yml
  format: yaml
  label: BloomAPI Reactions API
  slug: bloomapi-reactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-reactions-api-openapi.yml
- filename: bloomapi-teams-api-openapi.yml
  format: yaml
  label: BloomAPI Teams API
  slug: bloomapi-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-teams-api-openapi.yml
- filename: bloomapi-users-api-openapi.yml
  format: yaml
  label: BloomAPI Users API
  slug: bloomapi-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-users-api-openapi.yml
- filename: bloomapi-workspaces-api-openapi.yml
  format: yaml
  label: BloomAPI Workspaces API
  slug: bloomapi-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-workspaces-api-openapi.yml
consequence_counts:
  physical: 3
  read: 28
  safety-critical: 1
  write: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: BloomAPI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /campaigns/{campaignId}/stop
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /me/conversations/{conversationId}/messages
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /messages:batch
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /patient-messages
operation_count: 50
overview: 'BloomAPI exposes 50 API operations that an AI agent could call, of which 22 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 28 read, 18 write, 3 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: BloomAPI
provider_slug: bloomapi
slug: bloomapi-agentic-access
source_filename: bloomapi-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: generated\nsource: openapi/bloomapi-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 50\n  by_action_class:\n    connected: 28\n    acting: 22\n  by_consequence:\n    read: 28\n    write: 18\n    physical: 3\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /organization\n  method: get\n  operationId: getOrganization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspace\n  method: get\n  operationId: getWorkspace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /patients\n  method: get\n  operationId: listPatients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - patients.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /patients\n  method: post\n  operationId: createPatient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - patients.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /patients/{patientId}\n  method: get\n  operationId: getPatient\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - patients.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /patients/{patientId}\n  method: patch\n  operationId: updatePatient\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    scope:\n    - patients.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /patients/{patientId}\n  method: delete\n  operationId: deletePatient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - patients.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /patient-imports\n  method: post\n  operationId: createPatientImport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - patients.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /patient-imports/{importId}\n  method: get\n  operationId: getPatientImport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - patients.write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /patient-messages\n  method: get\n  operationId: listPatientMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - messages.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /patient-messages\n  method: post\n  operationId: sendMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - messages.write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /messages:batch\n\
  \  method: post\n  operationId: sendMessageBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - messages.write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /patient-messages/{messageId}\n  method: get\n  operationId: getPatientMessage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - messages.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /patient-conversations\n  method: get\n  operationId: listPatientConversations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - messages.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /patient-conversations/{conversationId}\n\
  \  method: get\n  operationId: getPatientConversation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - messages.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /phone-numbers\n  method: get\n  operationId: listPhoneNumbers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - messages.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns\n  method: get\n  operationId: listCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - messages.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns\n  method: post\n  operationId: createCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - messages.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaignId}\n  method: get\n  operationId: getCampaign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - messages.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{campaignId}\n  method: patch\n  operationId: updateCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - messages.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaignId}\n  method: delete\n  operationId: deleteCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - messages.write\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaignId}/recipients\n  method: get\n  operationId: listCampaignRecipients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - messages.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{campaignId}/recipients\n  method: post\n  operationId: addCampaignRecipients\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - messages.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaignId}/recipients/remove\n  method: post\n  operationId: removeCampaignRecipients\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n  \
  \  subject: required\n    scope:\n    - messages.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaignId}/start\n  method: post\n  operationId: startCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - messages.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaignId}/pause\n  method: post\n  operationId: pauseCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - messages.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /campaigns/{campaignId}/stop\n  method: post\n  operationId: stopCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - messages.write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /me\n  method: get\n  operationId: getProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - messages.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/messages\n  method: get\n  operationId: listMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - messages.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/messages/{messageId}\n  method: get\n  operationId: getMessage\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - messages.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/messages/{messageId}/reactions\n  method: get\n  operationId: listReactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - messages.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/messages/{messageId}/reactions\n  method: post\n  operationId: createReaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - messages.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/messages/{messageId}/reactions\n  method: delete\n  operationId: deleteReaction\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    scope:\n    - messages.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/conversations\n  method: get\n  operationId: listConversations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - messages.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/conversations/{conversationId}\n  method: get\n  operationId: getConversation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - messages.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/conversations/{conversationId}/messages\n  method: post\n  operationId: createMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - messages.write\n\
  \    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/conversations/{conversationId}/participants\n  method: get\n  operationId: listParticipants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - messages.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users\n  method: get\n  operationId: listUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - messages.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{userId}\n  method: get\n  operationId: getUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - messages.read\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /workspaces\n  method: get\n  operationId: listWorkspaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /members\n  method: get\n  operationId: listMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /members\n  method: post\n  operationId: createMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /members/{memberId}\n  method: get\n  operationId: getMember\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /members/{memberId}\n\
  \  method: patch\n  operationId: updateMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /members/{memberId}\n  method: delete\n  operationId: deleteMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams\n  method: get\n  operationId: listTeams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{teamId}/members\n  method: post\n  operationId: addTeamMember\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{teamId}/members/{memberId}\n  method: delete\n  operationId: removeTeamMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /member-events\n  method: get\n  operationId: listMemberEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /audit-events\n  method: get\n  operationId: listAuditEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/bloomapi/agentic-access/bloomapi-agentic-access.yml
summary_line: 50 operations · 22 acting · 1 human-in-the-loop
tags:
- HIPAA Texting
- Patient Communication
- Healthcare Messaging
- Team Messaging
- Broadcast SMS
- Video Visits
- Patient API
---
