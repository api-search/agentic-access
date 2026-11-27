---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 17
api_specs:
- filename: adaptive-security-audit-logs-api-openapi.yml
  format: yaml
  label: Adaptive Security Audit Logs API
  slug: adaptive-security-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptive-security/openapi/adaptive-security-audit-logs-api-openapi.yml
- filename: adaptive-security-groups-api-openapi.yml
  format: yaml
  label: Adaptive Security Groups API
  slug: adaptive-security-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptive-security/openapi/adaptive-security-groups-api-openapi.yml
- filename: adaptive-security-phishing-api-openapi.yml
  format: yaml
  label: Adaptive Security Phishing API
  slug: adaptive-security-phishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptive-security/openapi/adaptive-security-phishing-api-openapi.yml
- filename: adaptive-security-training-api-openapi.yml
  format: yaml
  label: Adaptive Security Training API
  slug: adaptive-security-training-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptive-security/openapi/adaptive-security-training-api-openapi.yml
- filename: adaptive-security-users-api-openapi.yml
  format: yaml
  label: Adaptive Security Users API
  slug: adaptive-security-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptive-security/openapi/adaptive-security-users-api-openapi.yml
- filename: adaptive-security-email-security-api-openapi.yml
  format: yaml
  label: Adaptive Security Email Security API
  slug: adaptive-security-email-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptive-security/openapi/adaptive-security-email-security-api-openapi.yml
- filename: adaptive-security-webhooks-api-openapi.yml
  format: yaml
  label: Adaptive Security Webhooks API
  slug: adaptive-security-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptive-security/openapi/adaptive-security-webhooks-api-openapi.yml
consequence_counts:
  read: 17
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Adaptive Security Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 21
overview: 'Adaptive Security exposes 21 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Adaptive Security
provider_slug: adaptive-security
slug: adaptive-security-agentic-access
source_filename: adaptive-security-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/adaptive-security-audit-logs-api-openapi.yml, openapi/adaptive-security-email-security-api-openapi.yml,\n  openapi/adaptive-security-groups-api-openapi.yml, openapi/adaptive-security-phishing-api-openapi.yml,\n  openapi/adaptive-security-training-api-openapi.yml, openapi/adaptive-security-users-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 17\n    acting: 4\n  by_consequence:\n    read: 17\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v2/audit-logs\n  method: get\n  operationId: listAuditLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n- path: /v2/audit-logs/{auditLogId}\n  method: get\n  operationId: getAuditLog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email-security/security-events/{eventId}\n  method: get\n  operationId: getSecurityEvent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email-security/security-events/{eventId}/remediate\n  method: post\n  operationId: remediateSecurityEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email-security/security-events/{eventId}/undo-remediation\n  method: post\n  operationId:\
  \ undoSecurityEventRemediation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email-security/settings/rules\n  method: get\n  operationId: listRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email-security/settings/rules\n  method: post\n  operationId: createRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email-security/settings/rules/{id}\n  method: delete\n  operationId: deleteRule\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/groups\n  method: get\n  operationId: listGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/groups/{groupId}\n  method: get\n  operationId: getGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/groups/{groupId}/users\n  method: get\n  operationId: getGroupMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/phishing/campaigns\n  method: get\n  operationId: listPhishingCampaigns\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/phishing/campaigns/enrollments\n  method: get\n  operationId: getPhishingEnrollments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/phishing/campaigns/{campaignId}\n  method: get\n  operationId: getPhishingCampaign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/phishing/campaigns/{campaignId}/simulations\n  method: get\n  operationId: listCampaignSimulations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/phishing/simulations/{simulationId}\n  method: get\n  operationId: getSimulation\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/training/campaigns\n  method: get\n  operationId: listTrainingCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/training/campaigns/enrollments\n  method: get\n  operationId: getTrainingCampaignEnrollments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/training/campaigns/{campaignId}\n  method: get\n  operationId: getTrainingCampaign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/users\n  method: get\n  operationId: listUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v2/users/{userId}\n  method: get\n  operationId: getUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/adaptive-security/agentic-access/adaptive-security-agentic-access.yml
summary_line: 21 operations · 4 acting
tags:
- Company
- Security
- Cybersecurity
- Security Awareness Training
- Phishing Simulation
- Deepfake Defense
- AI Governance
- Social-Engineering
- Reporting
- Compliance
---
