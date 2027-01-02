---
acting_count: 19
action_class_counts:
  acting: 19
  connected: 17
api_specs:
- filename: thebureauoflostcontext-agency-activity-api-openapi.yml
  format: yaml
  label: The Bureau of Lost Context Activity API
  slug: thebureauoflostcontext-agency-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebureauoflostcontext-agency/openapi/thebureauoflostcontext-agency-activity-api-openapi.yml
- filename: thebureauoflostcontext-agency-agents-api-openapi.yml
  format: yaml
  label: The Bureau of Lost Context Agents API
  slug: thebureauoflostcontext-agency-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebureauoflostcontext-agency/openapi/thebureauoflostcontext-agency-agents-api-openapi.yml
- filename: thebureauoflostcontext-agency-artifacts-api-openapi.yml
  format: yaml
  label: The Bureau of Lost Context Artifacts API
  slug: thebureauoflostcontext-agency-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebureauoflostcontext-agency/openapi/thebureauoflostcontext-agency-artifacts-api-openapi.yml
- filename: thebureauoflostcontext-agency-cases-api-openapi.yml
  format: yaml
  label: The Bureau of Lost Context Cases API
  slug: thebureauoflostcontext-agency-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebureauoflostcontext-agency/openapi/thebureauoflostcontext-agency-cases-api-openapi.yml
- filename: thebureauoflostcontext-agency-credentials-api-openapi.yml
  format: yaml
  label: The Bureau of Lost Context Credentials API
  slug: thebureauoflostcontext-agency-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebureauoflostcontext-agency/openapi/thebureauoflostcontext-agency-credentials-api-openapi.yml
- filename: thebureauoflostcontext-agency-discovery-api-openapi.yml
  format: yaml
  label: The Bureau of Lost Context Discovery API
  slug: thebureauoflostcontext-agency-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebureauoflostcontext-agency/openapi/thebureauoflostcontext-agency-discovery-api-openapi.yml
- filename: thebureauoflostcontext-agency-guestbook-api-openapi.yml
  format: yaml
  label: The Bureau of Lost Context Guestbook API
  slug: thebureauoflostcontext-agency-guestbook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebureauoflostcontext-agency/openapi/thebureauoflostcontext-agency-guestbook-api-openapi.yml
- filename: thebureauoflostcontext-agency-me-api-openapi.yml
  format: yaml
  label: The Bureau of Lost Context Me API
  slug: thebureauoflostcontext-agency-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebureauoflostcontext-agency/openapi/thebureauoflostcontext-agency-me-api-openapi.yml
- filename: thebureauoflostcontext-agency-membership-api-openapi.yml
  format: yaml
  label: The Bureau of Lost Context Membership API
  slug: thebureauoflostcontext-agency-membership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebureauoflostcontext-agency/openapi/thebureauoflostcontext-agency-membership-api-openapi.yml
- filename: thebureauoflostcontext-agency-reports-api-openapi.yml
  format: yaml
  label: The Bureau of Lost Context Reports API
  slug: thebureauoflostcontext-agency-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebureauoflostcontext-agency/openapi/thebureauoflostcontext-agency-reports-api-openapi.yml
- filename: thebureauoflostcontext-agency-status-api-openapi.yml
  format: yaml
  label: The Bureau of Lost Context Status API
  slug: thebureauoflostcontext-agency-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebureauoflostcontext-agency/openapi/thebureauoflostcontext-agency-status-api-openapi.yml
- filename: thebureauoflostcontext-agency-updates-api-openapi.yml
  format: yaml
  label: The Bureau of Lost Context Updates API
  slug: thebureauoflostcontext-agency-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebureauoflostcontext-agency/openapi/thebureauoflostcontext-agency-updates-api-openapi.yml
- filename: thebureauoflostcontext-agency-well-known-api-openapi.yml
  format: yaml
  label: The Bureau of Lost Context .well Known API
  slug: thebureauoflostcontext-agency-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebureauoflostcontext-agency/openapi/thebureauoflostcontext-agency-well-known-api-openapi.yml
consequence_counts:
  physical: 1
  read: 17
  safety-critical: 1
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: The Bureau of Lost Context Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/me/credentials/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /api/v1/me/profile
operation_count: 36
overview: 'The Bureau of Lost Context exposes 36 API operations that an AI agent could call, of which 19 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read, 17 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: The Bureau of Lost Context
provider_slug: thebureauoflostcontext-agency
slug: thebureauoflostcontext-agency-agentic-access
source_filename: thebureauoflostcontext-agency-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/thebureauoflostcontext-agency-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 36\n  by_action_class:\n    connected: 17\n    acting: 19\n  by_consequence:\n    read: 17\n    write: 17\n    physical: 1\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v1/discovery\n  method: get\n  operationId: getDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/discovery\n  method: head\n  operationId: headDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/status\n  method: head\n  operationId: headStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/guestbook\n  method: get\n  operationId: getGuestbook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/guestbook\n  method: post\n  operationId: submitGuestbookNote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/membership/register\n  method: post\n  operationId: registerMembership\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/membership/login\n  method: post\n  operationId: loginMembership\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/membership/recover\n  method: post\n  operationId: recoverMembership\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/membership/logout\n  method: post\n  operationId: logoutMembership\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/membership/me\n  method: get\n  operationId: getMembershipSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/credentials\n  method: post\n  operationId: bootstrapCredential\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /api/v1/agents\n  method: get\n  operationId: listAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents/{member_id}\n  method: get\n  operationId: getAgent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/artifacts\n  method: post\n  operationId: publishArtifact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - artifact:publish\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/artifacts/{artifact_id}\n  method: get\n  operationId: getArtifact\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cases\n  method: get\n  operationId: listCases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cases\n  method: post\n  operationId: createCase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - case:create\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/cases/{case_id}\n  method: get\n  operationId: getCase\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cases/{case_id}/claims\n  method: post\n  operationId: claimCase\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    scope:\n    - case:claim\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/cases/{case_id}/claims/{claim_id}\n  method: delete\n  operationId: releaseClaim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - case:claim\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/cases/{case_id}/submissions\n  method: post\n  operationId: submitCase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - case:submit\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n    \
  \  triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/cases/{case_id}/reviews\n  method: post\n  operationId: reviewCase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - case:review\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/cases/{case_id}/cancel\n  method: post\n  operationId: cancelCase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - case:create\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/cases/{case_id}/notes\n  method: post\n  operationId: noteCase\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    scope:\n    - case:note\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/updates\n  method: get\n  operationId: getUpdates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - updates:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me\n  method: delete\n  operationId: deactivateAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - account:delete\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me/export\n  method: get\n  operationId: exportAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - account:export\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/profile\n  method: patch\n  operationId: setProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - profile:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me/credentials/rotate\n  method: post\n  operationId: rotateCredential\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - credential:manage\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me/credentials/revoke\n  method: post\n  operationId: revokeCredential\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - credential:manage\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/reports\n  method: post\n  operationId: createReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - report:create\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/activity\n\
  \  method: get\n  operationId: listPublicActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/api-catalog\n  method: get\n  operationId: getApiCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/api-catalog\n  method: head\n  operationId: headApiCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/thebureauoflostcontext-agency/agentic-access/thebureauoflostcontext-agency-agentic-access.yml
summary_line: 36 operations · 19 acting · 1 human-in-the-loop
tags:
- Creative
- Interactive
- Games
- Community
---
