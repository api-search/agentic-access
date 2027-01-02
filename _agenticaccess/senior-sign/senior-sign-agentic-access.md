---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 12
api_specs:
- filename: senior-sign-communities-api-openapi.yml
  format: yaml
  label: Senior Sign Communities API
  slug: senior-sign-communities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senior-sign/openapi/senior-sign-communities-api-openapi.yml
- filename: senior-sign-companies-api-openapi.yml
  format: yaml
  label: Senior Sign Companies API
  slug: senior-sign-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senior-sign/openapi/senior-sign-companies-api-openapi.yml
- filename: senior-sign-packets-api-openapi.yml
  format: yaml
  label: Senior Sign Packets API
  slug: senior-sign-packets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senior-sign/openapi/senior-sign-packets-api-openapi.yml
- filename: senior-sign-residents-api-openapi.yml
  format: yaml
  label: Senior Sign Residents API
  slug: senior-sign-residents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senior-sign/openapi/senior-sign-residents-api-openapi.yml
- filename: senior-sign-users-api-openapi.yml
  format: yaml
  label: Senior Sign Users API
  slug: senior-sign-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senior-sign/openapi/senior-sign-users-api-openapi.yml
consequence_counts:
  read: 12
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Senior Sign Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 21
overview: 'Senior Sign exposes 21 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Senior Sign
provider_slug: senior-sign
slug: senior-sign-agentic-access
source_filename: senior-sign-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/senior-sign-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 12\n    acting: 9\n  by_consequence:\n    read: 12\n    write: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /companies\n  method: get\n  operationId: getCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{companyId}/communities\n  method: get\n  operationId: getCompaniesByCompanyIdCommunities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /companies/{companyId}/communities/{communityId}/packets\n  method: get\n  operationId: getCompaniesByCompanyIdCommunitiesByCommunityIdPackets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{companyId}/communities/{communityId}/packets/{packetId}\n  method: get\n  operationId: getCompaniesByCompanyIdCommunitiesByCommunityIdPacketsByPacketId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{companyId}/communities/{communityId}/residents\n  method: get\n  operationId: getCompaniesByCompanyIdCommunitiesByCommunityIdResidents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{companyId}/communities/{communityId}/residents\n  method: post\n\
  \  operationId: postCompaniesByCompanyIdCommunitiesByCommunityIdResidents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /companies/{companyId}/communities/{communityId}/residents/{id}\n  method: get\n  operationId: getCompaniesByCompanyIdCommunitiesByCommunityIdResidentsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{companyId}/communities/{communityId}/residents/{id}\n  method: delete\n  operationId: deleteCompaniesByCompanyIdCommunitiesByCommunityIdResidentsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n  \
  \    human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /companies/{companyId}/communities/{communityId}/residents/{id}\n  method: patch\n  operationId: patchCompaniesByCompanyIdCommunitiesByCommunityIdResidentsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /companies/{companyId}/communities/{communityId}/residents/{residentId}/packets\n  method: get\n  operationId: getCompaniesByCompanyIdCommunitiesByCommunityIdResidentsByResidentIdPackets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{companyId}/communities/{communityId}/residents/{residentId}/packets\n  method:\
  \ post\n  operationId: postCompaniesByCompanyIdCommunitiesByCommunityIdResidentsByResidentIdPackets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /companies/{companyId}/communities/{communityId}/residents/{residentId}/packets/{packetId}\n  method: get\n  operationId: getCompaniesByCompanyIdCommunitiesByCommunityIdResidentsByResidentIdPacketsByPacketId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{companyId}/communities/{communityId}/residents/{residentId}/packets/{packetId}\n  method: delete\n  operationId: deleteCompaniesByCompanyIdCommunitiesByCommunityIdResidentsByResidentIdPacketsByPacketId\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /companies/{companyId}/communities/{communityId}/residents/{residentId}/packets/{packetId}\n  method: patch\n  operationId: patchCompaniesByCompanyIdCommunitiesByCommunityIdResidentsByResidentIdPacketsByPacketId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /companies/{companyId}/communities/{id}\n  method: get\n  operationId: getCompaniesByCompanyIdCommunitiesById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /companies/{id}\n  method: get\n  operationId: getCompaniesById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users\n  method: get\n  operationId: getUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users\n  method: post\n  operationId: postUsers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/{id}\n  method: get\n  operationId: getUsersById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{id}\n  method: delete\n\
  \  operationId: deleteUsersById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/{id}\n  method: patch\n  operationId: patchUsersById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/senior-sign/agentic-access/senior-sign-agentic-access.yml
summary_line: 21 operations · 9 acting
tags:
- Senior Living
- Move‑in Platform
- Integration
- Compliance
- Reporting
- Onboarding
---
