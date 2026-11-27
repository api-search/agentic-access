---
acting_count: 17
action_class_counts:
  acting: 17
  connected: 18
api_specs:
- filename: cherishedbook-com-auth-api-openapi.yml
  format: yaml
  label: Cherished Book Auth API
  slug: cherishedbook-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cherishedbook-com/openapi/cherishedbook-com-auth-api-openapi.yml
- filename: cherishedbook-com-contributions-api-openapi.yml
  format: yaml
  label: Cherished Book Contributions API
  slug: cherishedbook-com-contributions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cherishedbook-com/openapi/cherishedbook-com-contributions-api-openapi.yml
- filename: cherishedbook-com-me-api-openapi.yml
  format: yaml
  label: Cherished Book Me API
  slug: cherishedbook-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cherishedbook-com/openapi/cherishedbook-com-me-api-openapi.yml
- filename: cherishedbook-com-memorials-api-openapi.yml
  format: yaml
  label: Cherished Book Memorials API
  slug: cherishedbook-com-memorials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cherishedbook-com/openapi/cherishedbook-com-memorials-api-openapi.yml
- filename: cherishedbook-com-organization-api-openapi.yml
  format: yaml
  label: Cherished Book Organization API
  slug: cherishedbook-com-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cherishedbook-com/openapi/cherishedbook-com-organization-api-openapi.yml
- filename: cherishedbook-com-owners-api-openapi.yml
  format: yaml
  label: Cherished Book Owners API
  slug: cherishedbook-com-owners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cherishedbook-com/openapi/cherishedbook-com-owners-api-openapi.yml
- filename: cherishedbook-com-ping-api-openapi.yml
  format: yaml
  label: Cherished Book Ping API
  slug: cherishedbook-com-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cherishedbook-com/openapi/cherishedbook-com-ping-api-openapi.yml
consequence_counts:
  physical: 2
  read: 18
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Cherished Book Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /memorials
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /memorials/{onboarding}/invitation
operation_count: 35
overview: 'Cherished Book exposes 35 API operations that an AI agent could call, of which 17 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read, 15 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Cherished Book
provider_slug: cherishedbook-com
slug: cherishedbook-com-agentic-access
source_filename: cherishedbook-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-03'\nmethod: generated\nsource: openapi/cherishedbook-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 35\n  by_action_class:\n    acting: 17\n    connected: 18\n  by_consequence:\n    write: 15\n    read: 18\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /auth/device\n  method: post\n  operationId: startDeviceAuthorization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/token\n  method: post\n  operationId: collectDeviceToken\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ping\n  method: get\n  operationId: ping\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organization\n  method: get\n  operationId: getOrganization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /owners\n  method: get\n  operationId: listOwners\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /memorials\n  method: get\n  operationId: listMemorials\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /memorials\n  method: post\n  operationId: provisionMemorial\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /memorials/{memorial}\n  method: get\n  operationId: getMemorial\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /memorials/{onboarding}/invitation\n  method: post\n  operationId: resendInvitation\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n  \
  \  escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates\n  method: get\n  operationId: listTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/memorials\n  method: get\n  operationId: listMyMemorials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/memorials\n  method: post\n  operationId: createMyMemorial\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/memorials/{memorial}\n  method: get\n  operationId: getMyMemorial\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/memorials/{memorial}\n  method: patch\n  operationId: updateMemorial\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/memorials/{memorial}\n  method: delete\n  operationId: deleteMemorial\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/memorials/{memorial}/status\n  method: get\n  operationId: getMemorialStatus\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/drafts/{onboarding}\n  method: get\n  operationId: getDraftStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/memorials/{memorial}/visits\n  method: get\n  operationId: showVisits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/memorials/{memorial}/fund\n  method: get\n  operationId: showFund\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/memorials/{memorial}/fund\n  method: put\n  operationId: setFund\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/memorials/{memorial}/fund\n  method: delete\n  operationId: deleteFund\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/memorials/{memorial}/broadcasts\n  method: get\n  operationId: listBroadcasts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/memorials/{memorial}/broadcasts\n  method: post\n  operationId: postBroadcast\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/events/{event}/rsvps\n  method: get\n  operationId: listRsvps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/memorials/{memorial}/share-link\n  method: post\n  operationId: createShareLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/memorials/{memorial}/exports\n  method: post\n  operationId: createExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/memorials/{memorial}/exports/{export}\n  method: get\n  operationId: showExport\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/memorials/{memorial}/media\n  method: post\n  operationId: createMemorialUpload\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /memorials/{memorial}/contributions\n  method: get\n  operationId: listContributions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contributions/{contribution}/approve\n  method: post\n  operationId: approveContribution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contributions/{contribution}\n\
  \  method: delete\n  operationId: hideContribution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contributions/{contribution}/reject\n  method: post\n  operationId: rejectContribution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contributions/{contribution}/pin\n  method: post\n  operationId: pinContribution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n    \
  \  triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contributions/{contribution}/unpin\n  method: post\n  operationId: unpinContribution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contributions/{contribution}/restore\n  method: post\n  operationId: restoreContribution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/cherishedbook-com/agentic-access/cherishedbook-com-agentic-access.yml
summary_line: 35 operations · 17 acting
tags:
- Company
- Memorials
- Online Memorials
- Funeral Services
- Grief Support
- Consumer
- MCP
- AI Agents
---
