---
acting_count: 0
action_class_counts:
  connected: 16
api_specs:
- filename: herdsecurity-io-audit-logs-api-openapi.yml
  format: yaml
  label: Herd Security Audit Logs API
  slug: herdsecurity-io-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herdsecurity-io/openapi/herdsecurity-io-audit-logs-api-openapi.yml
- filename: herdsecurity-io-enrollments-api-openapi.yml
  format: yaml
  label: Herd Security Enrollments API
  slug: herdsecurity-io-enrollments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herdsecurity-io/openapi/herdsecurity-io-enrollments-api-openapi.yml
- filename: herdsecurity-io-groups-api-openapi.yml
  format: yaml
  label: Herd Security Groups API
  slug: herdsecurity-io-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herdsecurity-io/openapi/herdsecurity-io-groups-api-openapi.yml
- filename: herdsecurity-io-integration-evidence-api-openapi.yml
  format: yaml
  label: Herd Security Integration / Evidence API
  slug: herdsecurity-io-integration-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herdsecurity-io/openapi/herdsecurity-io-integration-evidence-api-openapi.yml
- filename: herdsecurity-io-phishing-api-openapi.yml
  format: yaml
  label: Herd Security Phishing API
  slug: herdsecurity-io-phishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herdsecurity-io/openapi/herdsecurity-io-phishing-api-openapi.yml
- filename: herdsecurity-io-points-api-openapi.yml
  format: yaml
  label: Herd Security Points API
  slug: herdsecurity-io-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herdsecurity-io/openapi/herdsecurity-io-points-api-openapi.yml
- filename: herdsecurity-io-tags-api-openapi.yml
  format: yaml
  label: Herd Security Tags API
  slug: herdsecurity-io-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herdsecurity-io/openapi/herdsecurity-io-tags-api-openapi.yml
- filename: herdsecurity-io-tracks-api-openapi.yml
  format: yaml
  label: Herd Security Tracks API
  slug: herdsecurity-io-tracks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herdsecurity-io/openapi/herdsecurity-io-tracks-api-openapi.yml
- filename: herdsecurity-io-trainings-api-openapi.yml
  format: yaml
  label: Herd Security Trainings API
  slug: herdsecurity-io-trainings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herdsecurity-io/openapi/herdsecurity-io-trainings-api-openapi.yml
- filename: herdsecurity-io-users-api-openapi.yml
  format: yaml
  label: Herd Security Users API
  slug: herdsecurity-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herdsecurity-io/openapi/herdsecurity-io-users-api-openapi.yml
consequence_counts:
  read: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Herd Security Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'Herd Security exposes 16 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Herd Security
provider_slug: herdsecurity-io
slug: herdsecurity-io-agentic-access
source_filename: herdsecurity-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/herdsecurity-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 16\n  by_consequence:\n    read: 16\n  human_in_the_loop_required: 0\noperations:\n- path: /tags\n  method: get\n  operationId: listTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags/{tag_id}/trainings\n  method: get\n  operationId: listTagTrainings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trainings\n  method: get\n  operationId: listTrainings\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks\n  method: get\n  operationId: listTracks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups\n  method: get\n  operationId: listGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{group_id}/members\n  method: get\n  operationId: listGroupMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /phishing/campaigns\n  method: get\n  operationId: listPhishingCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n \
  \   audit: none\n- path: /phishing/campaigns/{campaign_id}/recipients\n  method: get\n  operationId: listPhishingCampaignRecipients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users\n  method: get\n  operationId: listUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/lookup\n  method: get\n  operationId: lookupUserByEmail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /points\n  method: get\n  operationId: listUserPoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enrollments\n  method: get\n  operationId: listEnrollments\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integration/frameworks\n  method: get\n  operationId: listFrameworks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integration/frameworks/{framework}/completions\n  method: get\n  operationId: listFrameworkCompletions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integration/policy-attestations\n  method: get\n  operationId: listPolicyAttestations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /audit-logs\n  method: get\n  operationId: listAuditLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/herdsecurity-io/agentic-access/herdsecurity-io-agentic-access.yml
summary_line: 16 operations
tags:
- Company
- Security Awareness Training
- Phishing Simulation
- Human Risk Management
- AI Governance
- Compliance
- MCP
- SCIM
---
