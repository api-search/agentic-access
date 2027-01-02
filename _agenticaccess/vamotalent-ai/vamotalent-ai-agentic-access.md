---
acting_count: 17
action_class_counts:
  acting: 17
  connected: 23
api_specs:
- filename: vamotalent-ai-contacts-api-openapi.yml
  format: yaml
  label: Vamo Contacts API
  slug: vamotalent-ai-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vamotalent-ai/openapi/vamotalent-ai-contacts-api-openapi.yml
- filename: vamotalent-ai-deep-research-api-openapi.yml
  format: yaml
  label: Vamo Deep Research API
  slug: vamotalent-ai-deep-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vamotalent-ai/openapi/vamotalent-ai-deep-research-api-openapi.yml
- filename: vamotalent-ai-developers-api-openapi.yml
  format: yaml
  label: Vamo Developers API
  slug: vamotalent-ai-developers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vamotalent-ai/openapi/vamotalent-ai-developers-api-openapi.yml
- filename: vamotalent-ai-discover-api-openapi.yml
  format: yaml
  label: Vamo Discover API
  slug: vamotalent-ai-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vamotalent-ai/openapi/vamotalent-ai-discover-api-openapi.yml
- filename: vamotalent-ai-pricing-api-openapi.yml
  format: yaml
  label: Vamo Pricing API
  slug: vamotalent-ai-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vamotalent-ai/openapi/vamotalent-ai-pricing-api-openapi.yml
- filename: vamotalent-ai-search-api-openapi.yml
  format: yaml
  label: Vamo Search API
  slug: vamotalent-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vamotalent-ai/openapi/vamotalent-ai-search-api-openapi.yml
- filename: vamotalent-ai-shortlists-api-openapi.yml
  format: yaml
  label: Vamo Shortlists API
  slug: vamotalent-ai-shortlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vamotalent-ai/openapi/vamotalent-ai-shortlists-api-openapi.yml
consequence_counts:
  read: 23
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Vamo Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 40
overview: 'Vamo exposes 40 API operations that an AI agent could call, of which 17 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read and 17 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Vamo
provider_slug: vamotalent-ai
slug: vamotalent-ai-agentic-access
source_filename: vamotalent-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/vamotalent-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 40\n  by_action_class:\n    connected: 23\n    acting: 17\n  by_consequence:\n    read: 23\n    write: 17\n  human_in_the_loop_required: 0\noperations:\n- path: /v2/pricing/catalog\n  method: get\n  operationId: getV2PricingCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/deep-research/reports/developers/{login}/pdf\n  method: get\n  operationId: getV2DeepResearchReportsDevelopersByLoginPdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v2/deep-research/reports/repos/{owner}/{name}/pdf\n  method: get\n  operationId: getV2DeepResearchReportsReposByOwnerByNamePdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/deep-research/reports/repos/{owner}/{name}/contributors\n  method: get\n  operationId: getV2DeepResearchReportsReposByOwnerByNameContributors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/developers/search\n  method: post\n  operationId: postV2DevelopersSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/developers/search/validate\n  method: post\n  operationId: postV2DevelopersSearchValidate\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/developers/similar\n  method: post\n  operationId: postV2DevelopersSimilar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/developers/fields\n  method: get\n  operationId: getV2DevelopersFields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/developers\n  method: post\n  operationId: postV2Developers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/developers/lookup\n  method: post\n  operationId: postV2DevelopersLookup\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/developers/enrich\n  method: get\n  operationId: getV2DevelopersEnrich\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/developers/emails\n  method: get\n  operationId: getV2DevelopersEmails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/developers/summaries\n  method: get\n  operationId: getV2DevelopersSummaries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/deep-research/jobs\n  method: post\n\
  \  operationId: postV2DeepResearchJobs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/deep-research/jobs\n  method: get\n  operationId: getV2DeepResearchJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/deep-research/jobs/{id}\n  method: get\n  operationId: getV2DeepResearchJobsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/deep-research/reports/developers/{login}\n  method: get\n  operationId: getV2DeepResearchReportsDevelopersByLogin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/deep-research/reports/repos/{owner}/{name}\n  method: get\n  operationId: getV2DeepResearchReportsReposByOwnerByName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/developers/{developerId}/notes\n  method: get\n  operationId: getV2DevelopersByDeveloperIdNotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/developers/{developerId}/shortlists\n  method: get\n  operationId: getV2DevelopersByDeveloperIdShortlists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/contacts\n  method: get\n  operationId: getV2Contacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n \
  \   subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/contacts\n  method: post\n  operationId: postV2Contacts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/contacts/{contactId}/notes\n  method: get\n  operationId: getV2ContactsByContactIdNotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/contacts/{contactId}/notes\n  method: post\n  operationId: postV2ContactsByContactIdNotes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v2/contacts/{contactId}/notes/{noteId}\n  method: patch\n  operationId: patchV2ContactsByContactIdNotesByNoteId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/contacts/{contactId}/notes/{noteId}\n  method: delete\n  operationId: deleteV2ContactsByContactIdNotesByNoteId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/contacts/do-not-contact\n  method: post\n  operationId: postV2ContactsDoNotContact\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/shortlists\n  method: get\n  operationId: getV2Shortlists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/shortlists\n  method: post\n  operationId: postV2Shortlists\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/shortlists/{id}\n  method: get\n  operationId: getV2ShortlistsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v2/shortlists/{id}\n  method: patch\n  operationId: patchV2ShortlistsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/shortlists/{id}\n  method: delete\n  operationId: deleteV2ShortlistsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/shortlists/{id}/members\n  method: post\n  operationId: postV2ShortlistsByIdMembers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/shortlists/{id}/members/remove\n  method: post\n  operationId: postV2ShortlistsByIdMembersRemove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/shortlists/{id}/members/move\n  method: post\n  operationId: postV2ShortlistsByIdMembersMove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/shortlists/{id}/members/pin\n  method: post\n  operationId: postV2ShortlistsByIdMembersPin\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/shortlists/{id}/members/copy\n  method: post\n  operationId: postV2ShortlistsByIdMembersCopy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/shortlists/{id}/notes\n  method: get\n  operationId: getV2ShortlistsByIdNotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/shortlists/{id}/notes\n  method: post\n  operationId: postV2ShortlistsByIdNotes\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/discover/lists\n  method: get\n  operationId: getV2DiscoverLists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/vamotalent-ai/agentic-access/vamotalent-ai-agentic-access.yml
summary_line: 40 operations · 17 acting
tags:
- Company
- Recruiting
- Developer Search
- GitHub
- Talent Sourcing
- Hiring
- MCP
- Artificial Intelligence
- Job
---
