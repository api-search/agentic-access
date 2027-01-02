---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 10
api_specs:
- filename: morressier-discussionservice-api-openapi.yml
  format: yaml
  label: Morressier Discussion Service API
  slug: morressier-discussionservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morressier/openapi/morressier-discussionservice-api-openapi.yml
- filename: morressier-organizationservice-api-openapi.yml
  format: yaml
  label: Morressier Organization Service API
  slug: morressier-organizationservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morressier/openapi/morressier-organizationservice-api-openapi.yml
- filename: morressier-posterservice-api-openapi.yml
  format: yaml
  label: Morressier Poster Service API
  slug: morressier-posterservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morressier/openapi/morressier-posterservice-api-openapi.yml
- filename: morressier-spieservice-api-openapi.yml
  format: yaml
  label: Morressier Spie Service API
  slug: morressier-spieservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morressier/openapi/morressier-spieservice-api-openapi.yml
- filename: morressier-userservice-api-openapi.yml
  format: yaml
  label: Morressier User Service API
  slug: morressier-userservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morressier/openapi/morressier-userservice-api-openapi.yml
- filename: morressier-event-service-api-openapi.yml
  format: yaml
  label: Morressier Event Service API
  slug: morressier-event-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morressier/openapi/morressier-event-service-api-openapi.yml
consequence_counts:
  read: 10
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Morressier Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'Morressier exposes 15 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Morressier
provider_slug: morressier
slug: morressier-agentic-access
source_filename: morressier-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/ppm-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 10\n    acting: 5\n  by_consequence:\n    read: 10\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /discussions\n  method: get\n  operationId: DiscussionService_List\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /discussions\n  method: post\n  operationId: DiscussionService_Submit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /discussions/permit\n  method: post\n  operationId: DiscussionService_Permit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /discussions/{discussion.id.value}\n  method: patch\n  operationId: DiscussionService_Update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /discussions/{id.value}\n  method: get\n  operationId: DiscussionService_Get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events/{event.id.value}\n  method: patch\n  operationId: EventService_UpdateEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /events/{id.value}\n  method: get\n  operationId: EventService_GetEvent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations\n  method: get\n  operationId: OrganizationService_GetOrganizations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations\n  method: post\n  operationId: OrganizationService_CreateOrganization\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/spie/decode-jwt\n  method: get\n  operationId: SpieService_DecodeJWT\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/spie/submission-start\n  method: get\n  operationId: SpieService_SubmissionStart\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{id}\n  method: get\n  operationId: OrganizationService_GetOrganization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /posters\n\
  \  method: get\n  operationId: PosterService_GetPosters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /posters/{id.value}\n  method: get\n  operationId: PosterService_GetPoster\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{id.value}\n  method: get\n  operationId: UserService_GetUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/morressier/agentic-access/morressier-agentic-access.yml
summary_line: 15 operations · 5 acting
tags:
- Company
- Science
- Research
- Platform
---
